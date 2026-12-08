# PoseWear interaction contract

## Business-context sources
ACCESS-POLICY.md is the accepted permission/session/data policy. README.md records existing gallery, local key/history, and attribution behavior. Server authorization is authoritative; frontend flags only reflect capabilities.

## Design context
DESIGN.md records taste. src/style.css is the canonical runtime token owner. Themes: light/dark. Locale: Chinese controls with the existing Chinese/English description switch.

## Canonical UI Map
| Capability | Canonical owner | Source of truth | Allowed variants | Verification |
|---|---|---|---|---|
| Form | src/access.js shared form renderer | ACCESS-POLICY.md | sign-in/setup/invite/password | integration + browser |
| Select/Listbox | existing native select | existing workbench | native OS popup | existing regression |
| Scrollbar | src/style.css root baseline | DESIGN.md | dialog geometry | computed style |
| Toast | src/feedback.js, APP.toast adapter | shared feedback primitive | success/info | gallery + invitation browser checks |
| CRUD | src/access.js account manager | ACCESS-POLICY.md | invite/grant/revoke | auth tests + browser |

## Flow ledger
| Operation | Pending | Success | Failure recovery | Source ref |
|---|---|---|---|---|
| Sign in | disable submit, fixed width | close dialog and refresh capabilities | generic credentials error, preserve email | ACCESS-POLICY.md |
| Bootstrap/accept invitation | disable duplicate submit | sign in and return to preferences | inline errors; password entered only by human in production | ACCESS-POLICY.md |
| Invite | pessimistic POST | one-time copyable code in dialog | retain email; no secret in toast | ACCESS-POLICY.md |
| Grant/revoke | explicit confirmation | refresh list and current capabilities | retain list and retry | ACCESS-POLICY.md |
| Adult mode | explicit age declaration before POST | refresh catalogue | default to ordinary contents on error/offline | ACCESS-POLICY.md |
| Search | local clear, IME-safe | show page 1 | retry retains query | existing gallery |
| Cancel/back | Escape or close | restore trigger focus | n/a | shared dialog |

## Navigation and overlays
More menu has a localized accessible name and keyboard access. One HTML dialog supplies inert background, focus trap, Escape, and focus restoration. Replace its content for confirmations rather than stacking multiple account dialogs. Phone layout respects visual viewport/safe-area and scrolls inside the dialog.

## Forms and async
All new forms use novalidate, associated labels, localized inline error/live region, masked secret inputs with show/hide controls, current/new-password autocomplete, first-invalid focus, abortable requests, and duplicate-submit protection. Failed authentication clears the password. Server error/timeout preserves non-secret input. No native alert/confirm/prompt in the account workflow.

## Permission and data
Capabilities come from /api/me. No permission or session token is persisted in localStorage. Mode/revocation/sign-out refresh other tabs without broadcasting credentials. Unknown or forbidden resources remain hidden. Favourites/recent IDs persist but unavailable items do not render images or text. Existing try-on library selections are cleared when no longer accessible; user uploads and generated history persist.

The entire depth gallery is restricted. The tab and attribution entry are hidden until permitted session mode is on, direct hashes return to ordinary browsing, and no public depth JSON is generated. Mode-off/revocation while viewing depth navigates to the pose gallery.

## WeChat acquisition
The public /invite/ page uses the supplied 404星球的猫 QR image and default keyword 邀请码. It displays actual readiness from the server, not a claim of delivery before integration is configured and verified. Existing codes remain redeemable when new issuance is paused.
Only encrypted, signed WeChat callbacks can issue bearer codes. One hashed sender gets one current code; consumed codes do not produce another registration. Expired unused codes may renew. Codes grant only administrator-configured viewing permission, never permission management.
Registration deep links put the code in the URL fragment, immediately remove it, and prefill only the form. Codes and secrets are not stored in localStorage or exposed by settings read APIs. WeChat settings use the shared form/modal; secret fields are masked and blank means preserve. Callback verification and last received-message state remain visible to the owner. The human supplies platform credentials and enables the server configuration.

## Dataset navigation
Gallery retains its existing local filters and load-more behavior. Admin users: server paging, 20 rows per page, search reset to page 1, no empty stranded page. Invitations and permission mutations invalidate the displayed page.

## Workbench output settings

The six primary outfit styles are 清透日常、温柔通勤、周末出街、约会氛围、轻甜学院、穿搭画报. New users default to 清透日常. Existing keep/studio/street/ecom/film/anime IDs remain selectable and persist without forced replacement. Switching workbench mode preserves the selected style. Each selection updates the generated English/Chinese prompt, pressed state and visible explanation; keyboard focus remains on the chosen button. Retaining the original background/light applies only the style's color treatment and clearly explains how to enable its setting. Primary photo prompts preserve the reference identity/outfit and request clear face/hair/fabric detail. Do not overwrite a manually edited prompt on style selection: explain the existing Reset action. Freeze style choices during generation.

API settings automatically fetch the current supplier's image-model list on open/provider selection and after debounced key/base/proxy edits. OpenAI and compatible relays use GET /models; Gemini follows nextPageToken and requires generateContent-compatible image models; Ark uses the documented image domain/output modalities. Exclude input-only vision and incompatible generation protocols. Model-list visibility does not prove quota, image-reference support or every output parameter. Label fallback presets as unverified, preserve saved or manually edited unlisted IDs, and offer refresh plus explicit manual entry. Requests are abortable, time out, and discard stale responses. Keep settings as a draft until Save; isolate each supplier's in-dialog credentials and never send another supplier's key on a switch. Persist only the saved active configuration in the existing local storage.

工作台保留横向生成记录及清空操作，新增「查看更多」进入独立的 #history 页面。历史页按生成时间倒序，每次读取 24 条，支持加载更多、原图预览/下载和在工作台打开；返回、浏览器前进后退、直接访问及刷新均可用。侧栏只读取最近 40 条，原记录不因新生成而自动淘汰；清空仍作用于当前可见账户的全部本机记录并支持撤销。沿用 IndexedDB 和账户隔离，账户切换立即清除旧页面与预览，异步旧结果不得重新出现。空态、读取失败重试、手机与深色模式均需可用。

历史页「从归档恢复」仅在浏览器读取清单与 PNG 原图，不上传图片到服务器。以原图 SHA-256 核对清单及已有可见记录，重复导入不新增重复行；提交时重新核对并与新生成写入共享锁，使用原子事务新增，不覆盖已有记录。清单、原图、尺寸或校验不一致时不写入。归档时间标明为记录时间，缺失信息留空，新增项标记「归档恢复」；可撤销本次新增，保留恢复前记录。账户切换取消未提交计划。验证重复与并发导入、时间键冲突、损坏文件、配额失败的原子回滚和账户隔离。

Clicking a generated result opens a native modal with the original Blob, actual pixel dimensions, fit-to-window/original-size controls and original-byte download. Support keyboard activation, Escape, backdrop/close, focus return, and internal scrolling on narrow screens. Comparison dragging must still work without opening the preview. Historical results use the same preview. While the preview is open, suppress workbench/gallery global shortcuts.

src/studio.js owns model-specific output capabilities; use the existing native selects and src/style.css tokens. Persist aspect ratio, resolution tier and GPT Image quality locally. Standard size and explicit medium quality are the defaults for GPT Image; higher settings state the cost/time tradeoff. Unsupported saved settings remain visible and block generation until corrected, without silently changing the model or tier. Freeze output settings during a run and preserve size/quality through protocol fallbacks. Gemini uses imageConfig; Seedream uses its own size capability; neither receives OpenAI quality. Unknown models expose conservative capabilities.

Read actual returned dimensions from the image bytes and retain request/actual metadata in history. Flag exact-size mismatches; Gemini dimensions are documented estimates rather than exact pixel requests. Download original bytes for both individual files and ZIPs. Do not label locally resized images as native high resolution. Browser request mocks verify parameters, supported/unsupported states, persistence, history, keyboard, narrow/dark layout, cancellation and byte-exact downloads without paid model calls.

Sunburst/Flare in GPT Image 2.5 and 2.6 use the documented native size capability and include xhigh/max/auto quality. Keep quality capabilities per model; preserve unsupported saved quality values visibly and block generation until corrected, with the quality field marked invalid. Model changes must not silently substitute rendering quality.

## Verification
Required: Node auth integration tests, public/private build audit, source syntax checks, production build, premium static audit, real-browser anonymous/login/preferences/admin/revocation flows, keyboard and narrow viewport. Preserve the existing workbench regression where applicable. Test old public URLs, HEAD/Range, missing cookie, forbidden session, expiry, CSRF, forged flags, cache exclusions, and unavailable auth service.
