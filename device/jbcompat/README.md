# jbcompat

Runtime jailbreak detection shared by `ioscpyd`, `ioscpyctl`, and the packaged
install scripts. Nothing here hard-codes a single prefix or injection stack.

## Prefix (`IOSPYJBPrefix`)

Resolution order is documented in `Paths.mm` (see the comment block at the top of
`prefixFromOwnPath` / `IOSPYJBPrefix`). In short: trust our install path when
`ioscpyd` is present there, then `JBROOT`, then `/var/jb`, else rootful empty
prefix.

## Layout (`IOSPYDetectLayout`)

| Condition | Layout |
|-----------|--------|
| Prefix `/var/jb` | `rootless` |
| Non-empty prefix, not `/var/jb` | `roothide` |
| Empty prefix, writable `/var`, Substrate or ElleKit present | `rootful` |
| Otherwise | `unknown` |

## Injection framework (`IOSPYInjectionFramework`)

Checks under `IOSPYPath(...)` in order: ElleKit, Substitute, Substrate (ElleKit
first because it ships a Substrate-compatible shim).

## Verifying on a device

With the daemon running and the tweak attached:

```bash
ioscpyctl capabilities
```

Expect JSON including `jailbreak_layout`, `jb_prefix`, `injection_framework`, and
the tweak-dependent flags (`stream_backends`, `clipboard`, `keyboard`,
`keyboard_suppression`, `clipboard_paste_prompt_bypass`). Fragile features
(`keyboard_suppression`, `clipboard_paste_prompt_bypass`) are only advertised on
iOS 16+ while `ioscpyhook` is connected to the frame channel.

Compare `jb_prefix` and layout against where packages actually installed (e.g.
`/var/jb/usr/bin/ioscpyd` on rootless, or a roothide-specific prefix).