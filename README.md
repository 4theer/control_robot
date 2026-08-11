# Robot Control Panel

A simple web-based control pad for sending directional commands (forward, backward, left, right, stop) to a robot. The frontend writes commands to a MySQL database, which the robot can then poll and act on.

**Live demo:** https://atheer-project.infinityfreeapp.com/

---

## How It Works

1. The user clicks a direction button on the control pad (`index.html`).
2. A `fetch()` request sends the command to `update_command.php` via `POST`.
3. `update_command.php` maps the button name to a single-character code and updates the one row (`id = 1`) in the `robot_state` table.
4. `get_state.php` can be polled (e.g. by the robot's controller) to read the current command and its last-updated timestamp.

| Button   | Stored value |
|----------|:---:|
| forward  | `f` |
| backward | `b` |
| left     | `l` |
| right    | `r` |
| stop     | `S` |

---

## Files

| File | Purpose |
|---|---|
| `index.html` | Frontend control pad UI |
| `update_command.php` | Receives a command via POST and updates `robot_state` |
| `get_state.php` | Returns the current command and timestamp as JSON |
| `db.php` | Database connection credentials (not committed — see below) |
| `setup.sql` | Creates the `robot_state` table and seeds the initial row |

---

## Setup / Deployment (InfinityFree)

1. **Create a MySQL database on InfinityFree**
   Control Panel → MySQL Databases → create a new database.
   Save the Hostname, Username, Password, and Database name.

2. **Create the table**
   phpMyAdmin → SQL tab → paste and run the contents of `setup.sql`.
   This creates the `robot_state` table with one row (`id = 1`) and an initial value of `"S"`.

3. **Configure the database connection**
   Open `db.php` and set your real values:
   ```php
   $host   = "sqlXXX.infinityfree.com";
   $user   = "epiz_XXXXXXXX";
   $pass   = "your_password_here";
   $dbname = "epiz_XXXXXXXX_control_db";
   ```

4. **Upload the files**
   Upload all five files (`db.php`, `update_command.php`, `get_state.php`, `index.html`, `setup.sql`) into the same folder inside `htdocs`, via File Manager or FTP.

5. **Test**
   Open the site in a browser, click any button, and confirm the status message updates under the button.
   In phpMyAdmin, run `SELECT * FROM robot_state;` to confirm the row updates.

---

## Bug Fix Log

**Issue:** All requests to `update_command.php` returned HTTP 500, and the frontend showed a generic "فشل الاتصال بالسيرفر" (connection failed) message.

**Cause:** `db.php` still contained a placeholder database name (`if0_42632586_XXX`) left over from the template, so `mysqli` failed to connect and the script died before returning valid JSON.

**Fix:** Replaced the placeholder with the actual database name and verified the database password against the InfinityFree control panel. After re-uploading `db.php`, requests returned HTTP 200 and the table updated correctly.

---

## Testing Evidence

The control pad was tested live on InfinityFree for all five commands:

- `forward` → stored as `"f"`, status message confirmed the update
- `left` → stored as `"l"`, status message confirmed the update
- `stop` → stored as `"S"`, status message confirmed the update
- Browser DevTools Network tab confirms `update_command.php` returning **200 OK** on repeated requests

---

## Notes

- To change the character encoding (e.g. use uppercase letters or numbers instead of lowercase letters), edit the `$map` array in `update_command.php`.
- `db.php` should be excluded from version control (`.gitignore`) or replaced with a `config.sample.php` template when pushing to GitHub, so real credentials are never committed.
