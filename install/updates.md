# One-click updates

Bridgr can update itself when the owner presses **Update now** in Settings. It's off until someone turns it on,
because the part that does the update (the updater) needs control of Docker on this server. Turn it on only if the
person who runs the server accepts that.

Without it, updates still work by hand: change the version on Bridgr's `image:` line in `compose.yaml`, then
`docker compose pull && docker compose up -d`. Data stays.

## Turn it on

Run these in the folder that holds `compose.yaml`.

1. In `compose.yaml`, under the `bridgr:` service, change `BRIDGR_UPDATER_ENABLED: "false"` to
   `BRIDGR_UPDATER_ENABLED: "true"`. Leave `BRIDGR_UPDATE_MODE` at `"manual"`.
2. Start Bridgr and the updater together:

   ```sh
   docker compose --profile updater up -d bridgr bridgr-updater
   ```

   Name the two services as shown, so the `https` service is left as it was (a trial on this computer doesn't
   run it).
3. Check: `docker compose ps` lists `bridgr-updater` as running, and Settings, Updates no longer says "Automatic
   updates are off".

The server must reach these addresses over HTTPS (port 443):

| Address | Why |
|---|---|
| `registry.bridgr-platform.com` | New versions are downloaded from here |
| `pkg-containers.githubusercontent.com` | The registry sends the download itself from here |
| `pzfnbvxroyocwlwryleq.supabase.co` | The licence check, which also says when a new version is ready |
| `us.i.posthog.com` | Only if the owner turned on diagnostics |

## What an update does

1. When a new version is ready, the owner (or an admin) sees it in Settings, Updates, and presses **Update now**,
   then **Confirm update**.
2. The updater checks that Eastridge signed the version, waits for running work to finish, backs up the data,
   downloads the new version and restarts Bridgr. Bridgr is unavailable for about 30 seconds.
3. It then checks that the new version is healthy and has confirmed its licence. If not within 5 minutes, it puts
   the previous version back by itself. Data is never deleted or overwritten.

Settings, Updates shows each step and the result.

## When something goes wrong

| What you saw | What to do |
|---|---|
| "The update to … did not complete. Bridgr rolled back to …" | Bridgr is working on its previous version. Nothing to do now. Usually the server couldn't reach an address above during the update. Check, then press Update now again. |
| "The update … did not complete. Ask your installation operator to check the updater log." | Nothing changed. `docker compose logs --tail 50 bridgr-updater` shows why. |
| "The updater could not restore a healthy version" | Run `docker compose up -d bridgr`, then `docker compose logs --tail 50 bridgr-updater`, and reply to the licence email with what it says. |
| Settings still says "Automatic updates are off" | Step 1 wasn't saved, or Bridgr wasn't restarted with step 2. |

## Turn it off

Set `BRIDGR_UPDATER_ENABLED` back to `"false"`, then `docker compose stop bridgr-updater` and
`docker compose up -d bridgr`. Don't run `docker compose down -v`: the volumes hold your data.
