# Chrono Force — VISUAL LOCKED OFFLINE CLEAN V4

Визуально зафиксированная офлайн-версия. Внешний вид сохранён от visual-locked базы; правки только внутри runtime.

Patch notes:
- hard localStorage repair/migration for old or broken user/persist data;
- unknown routes fallback to the main stopwatch screen;
- remote/login/license routes disabled;
- old auth/license wrapper removed from runtime path;
- online/offline license check listener removed;
- randomId legacy branch removed;
- no cloud runtime calls in main bundle.


## v6 PWA scope fix
- Explicit manifest start_url/scope/id for /chrono_force/.
- Internal generated remote URLs stay inside /chrono_force/.
- Added same-origin click guard to prevent iOS installed app from leaving PWA scope.
- Visual CSS/media/layout untouched.
