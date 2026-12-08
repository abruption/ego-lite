# Native popup attachment download requirement

[Issue #689](https://github.com/citrolabs/ego-lite/issues/689) covers attachments
opened by a link with `target="_blank"`. Chromium can create a transient tab,
save the attachment, and close that tab without committing a document.
`sourcePage.waitForEvent("download")` can time out even though the attachment
was saved. Retrying the click can download a second copy.

## Observed behavior

A loopback fixture on macOS ARM64 with ego-browser 0.6.4.31 and Chromium
158.0.8127.89 served one attachment per click. A same-tab link and a new-tab
link with a same-origin `download` attribute both returned the expected bytes.
The plain `target="_blank"` link produced a receipt with one popup. The exact
fixture bytes were found in a new download file, but the source Page's
waiter timed out after 5,500 ms. A run with the SDK built from `dev`
(`f35c165`) reproduced the three event outcomes. These trials used a same-origin GET with a direct attachment response. Issue
#689 reports the same symptom on Windows with ego lite 0.6.2.8.

The SDK arms the source target before dispatching the click. It consumes
`Page.downloadWillBegin` and `Page.downloadProgress` in that target's event
subscription. It tracks the temporary file after the start event supplies a
GUID. A popup receipt identifies a tab. We did not measure when that tab
closed, which target received the native event or whether a later subscription
could have caught it.

## Proposed host contract

For the popup's initial navigation only, associate an attachment with the
verified initiator frame and that frame's owning Page. The host needs to
correlate the source target, popup target, initial navigation identity, the
armed wait's ownership generation and the native download GUID. Use equivalent
internal identifiers if the host already tracks this association. A redirect
continues the initial navigation. A committed document or superseding
navigation ends the association. Use browser-side initiation metadata for
iframe and `noopener` cases. Leave the download unclaimed by the SDK when the
association cannot be proven. Keep that attachment under normal browser
handling.

Deliver `Page.downloadWillBegin` once to the initiating Page's armed wait.
Use the same GUID for `Page.downloadProgress` and the file written with
`allowAndName`. Preserve completion and cancellation even if the popup closes. Keep
`page.waitForEvent("download")` as a one-shot wait. If a click initiates several
downloads, it resolves only with the first associated start. Additional or
late events must never resolve a later wait. Timing out, finishing a round or
handing control to the user retires the associated wait generation.

Deliver downloads that start in an already committed popup document to that
popup's own wait. For example, wait on the popup Page before clicking a
download button in a PDF viewer. That flow falls outside the initial
attachment case.

The SDK cannot establish ownership from a filename, a shared download path or
a URL. Reliable host attribution would let it keep its current target-scoped
subscription and artifact handling without polling transient popup tabs or
changing browser-wide download settings. The exact binding, native event
routing and BrowserContext boundaries are for the host team to confirm.

## Acceptance

- Compare same-tab and initial new-tab attachments, including a redirect to
  an attachment and a link inside an iframe using `rel="noopener"`. The
  source wait receives one artifact with the expected bytes and filename.
  `download.page()` identifies the initiating frame's owning Page.
- Test two armed Pages in one TaskSpace, then Pages in separate TaskSpaces.
  Use the same URL and filename with distinguishable response bodies linked
  to each click. Verify that each Page receives its own bytes and that a
  download from the main browser window resolves neither wait.
- Verify completion and cancellation after the transient popup closes. Retire
  a wait and re-arm the same Page. A late start from the retired wait and a
  repeated start or late progress for an earlier GUID must leave the new
  wait and artifact unchanged.
- A popup that commits an HTML document remains an ordinary popup. The
  source download wait stays pending. A later attachment initiated in that
  document is delivered only to an armed wait on the popup Page.

## Minimal reproduction

Start this loopback fixture in a terminal. It serves synthetic data and does
not require an authenticated site.

```bash
python3 - <<'PY'
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Fixture(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass
    def do_GET(self):
        if self.path.startswith("/attachment/"):
            data = b"ego popup attachment fixture\n"
            self.send_response(200)
            self.send_header("Content-Type", "application/octet-stream")
            self.send_header("Content-Disposition", 'attachment; filename="fixture.txt"')
        else:
            data = b"""<!doctype html><title>Popup attachment fixture</title>
<a id="same-tab" href="/attachment/same-tab">Same tab</a>
<a id="new-tab" href="/attachment/new-tab" target="_blank">New tab</a>
<a id="download-attribute" href="/attachment/download-attribute"
   target="_blank" download="fixture.txt">Download attribute</a>"""
            self.send_response(200)
            self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

ThreadingHTTPServer(("127.0.0.1", 18793), Fixture).serve_forever()
PY
```

Run the following in another terminal with the installed CLI. The same script
can use a checkout's SDK by adding `--sdk-path "$PWD/package/ego-browser/dist/out/index.js"` to
`ego-browser nodejs` from the repository root after building the SDK.

```bash
ego-browser nodejs <<'EOF'
const task = await taskSpace("Popup attachment download reproduction");
const page = task.page("p1");
console.log({ taskSpaceId: task.spaceId });
await page.goto("http://127.0.0.1:18793/");
const { readFile } = await import("node:fs/promises");
for (const id of ["same-tab", "new-tab", "download-attribute"]) {
  const pending = page.waitForEvent("download", { timeout: 5_500 }).then(
    (download) => ({ download }),
    (error) => ({ error: error.message }),
  );
  const receipt = await page.click("#" + id);
  const { download, error } = await pending;
  const matches = download
    ? (await readFile(await download.path(), "utf8")) ===
      "ego popup attachment fixture\n"
    : null;
  await download?.delete();
  console.log({
    id, received: Boolean(download), matches,
    popups: receipt.popups?.length ?? 0, error,
  });
}
EOF
```

This procedure checks event delivery. The request count and missed file on disk
were verified separately with an instrumented fixture.

The failing case is `new-tab` with `popups: 1`, `received: false` and a timeout.
The other two cases should report `received: true` and `matches: true`.

Stop the fixture server after testing. To close the reproduction space, replace
`123` with the printed ID and run
`ego-browser nodejs -e 'await (await taskSpace(123)).finish({ keep: [] })'`.
Successful waits explicitly delete their fixture artifacts. A missed event can
leave a synthetic attachment in the download directory.
