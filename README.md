# Focus

A macOS menubar app that keeps one queue of things waiting on you:

- **Jira** tickets in your active sprint that need a response from you
- **Slack** DMs, group DMs, thread replies and @mentions you haven't answered
- **Tasks** you add yourself, with or without a deadline

Whatever has waited longest is at the top. New Slack messages and new Jira replies jump
above everything else, but among those, the oldest still comes first. Colors show how long
something has waited in business hours: green, then amber, then red. A `focus` command line
tool drives the same queue, which is handy for scripts and AI agents.

## What's new

Most recent first. To update, pull the latest code and run `make install` again.

**October 22, 2026**
- **Your own to-dos sit below what people are waiting on.** All your tasks (and their
  groups) now come after your Jira tickets and Slack messages, however old they are. Tasks
  with a deadline come first among them, soonest first, and still jump to the top when
  they're nearly due.
- **More ways to write a deadline.** "by 1130am" (no colon), "in 3 days", "in 2 weeks" and
  "on the 27th" now set a deadline. Days and weeks mean the end of your workday.

**October 15, 2026**
- **Slack opens in the Slack app.** Clicking a Slack item opens it straight in the Slack
  desktop app, at the right message or thread, without leaving a "Launching…" tab in your
  browser. If Focus can't use the app, it falls back to the web link as before.
- **Hidden means hidden, unless you're needed.** New setting **While hidden** (Settings →
  Panel). By default, something that needs you (a message, a reply, a deadline) brings a
  hidden Focus back and it stays; a ticket closing or being answered shows briefly, then
  Focus hides again. You can also choose **Show for everything** or **Never show**.
- **Task groups.** Group your tasks under a bold heading. Right-click any row and choose
  **New group above** or **below** (or **Make this a group** on a task), then right-click the
  heading to **Add task**, **Rename**, **Ungroup** or **Delete** it. Drag tasks into, out of
  and between groups; the heading lights up when the task you're dragging would land in it.
  Drag a heading to move the whole group. Inside a group, tasks with a deadline come first,
  soonest first; when one of them is close to due, the whole group jumps to the top.
- **Edit your tasks.** Right-click a task and choose **Edit** to change its text. Changing
  the time in the text moves the deadline ("by friday 3pm"), and removing it removes the timer.

**October 9, 2026**
- **Skip goes to the very bottom.** Skipping an item now always sends it to the end of the
  list, even below rows you've dragged to the end.

**October 7, 2026**
- **Drag to reorder.** Drag any row up or down to put it where you want; a blue line shows
  where it lands. It stays there while normal rules carry on around it. When something new
  happens on it (a reply, a deadline), it jumps to the top as usual and, once you've dealt
  with it, goes back to the normal order. To move the panel itself, drag its header or
  bottom bar.

**October 5, 2026**
- **Deadlines without "by".** A task ending in a day or time now gets a timer:
  "call Sam tomorrow at 10am", "check in on Wednesday", "send report Friday". A day with no
  time means the end of your workday (from Settings). "by 5pm" and "in 30 minutes" still work.

**October 2, 2026**
- **A Jira hiccup can't wipe the panel.** If Jira briefly reports no sprint tickets at all,
  Focus waits one more sync to confirm before marking anything REMOVED.

**October 1, 2026**
- **Amber means amber.** An item past its "green until" time now turns a clear amber
  straight away and deepens to red, instead of staying green-looking until halfway there.

**September 30, 2026**
- **Closed tickets leave right away.** A ticket you close now plays CLOSED on the next sync,
  even while Jira's search still lists it as in progress.
- **Team tags are handled once your team answers.** When someone tags a Slack group you're
  in (not you personally), Focus shows that one message and clears it once a member of the
  group replies in its thread. It no longer drags you into every later reply. Tags of
  groups you're not in no longer show up at all.
- **New: [What shows up in Focus, and why](docs/WHAT-SHOWS-UP.md).** Every rule in one
  place, with an FAQ.
- **Tickets you reported in other teams' queues.** A new **Tickets I reported** checkbox (on
  by default) pops a ticket you opened in another team's project (a support or service
  queue, say) when someone comments after you without tagging someone else, even if they
  don't @mention you. On tickets you reported in your own team's projects, only @mentions
  count: whoever is working it owns it. Focus works out your team's projects from your own
  sprint tickets, so there's nothing to set up.
- **Ignore people by email.** "Ignore comments from" now takes an email address (or a name,
  if only one person matches). Focus looks them up in Jira and shows their name in the list.
  If nobody matches, it says so in red and keeps what you typed so you can fix it.
- **Show less.** After "+N more" expands the list, a **Show less** button puts the panel back
  to your size. Hiding or quitting Focus while expanded also returns it to your size, instead
  of leaving it stuck tall.
- **Tickets you answered come back the next workday.** After you comment on a sprint ticket,
  it now returns at the start of your next workday (the start time in Settings; Friday
  comments return Monday), or after your "green until" time, whichever comes first. Before,
  a comment made after hours could keep a ticket hidden until the end of the next day.
- **Status colors mean the same thing in Jira and Slack.** Red means you need to do something
  (a failed sync, a missing token, an expired sign-in), green means connected, grey means off
  or not connected.
- **Jira settings work like Slack's.** Connect with **Connect Jira**; once connected, the
  email and token fields tuck away and you get **Reconnect** and **Disconnect**. Disconnect
  removes your token from the Keychain and clears your Jira items (your email is kept).
- **Choose which Jira items show.** A new **Show** row has **Sprint tickets** and
  **Mentions** checkboxes. Unticking one hides those items; ticking it again brings them
  back as they were.
- **Settings save as you go.** No more Save & Test: every change saves right away. The API
  token saves when you click Connect Jira (or press Return), since it has to be checked first.
- **Easier lists.** "Bot alerts from" (Slack) and "Ignore comments from" (Jira) are now lists:
  type an entry, press Return, and remove one with its minus button. No more commas.
- **Advanced opens with one click.** Click anywhere on the word "Advanced", not just the
  small arrow. The Settings window also grows and shrinks with its contents instead of
  shifting things out from under your cursor.
- **Consistent status lines.** Both sections now say "Synced at 9:56 AM: 2 tickets need you"
  (or "conversations"). The spinner only appears while connecting, not on every sync.

**September 29, 2026**
- **Jira token check.** Connecting without a token now tells you so, and a newly saved token
  is checked to make sure it really went into the Keychain.
- **Reactions count as a reply in Slack.** Reacting to any message in a conversation counts
  as responding, not just reacting to the newest one, so the waiting time is measured correctly.
- **No more double items for thread replies.** A reply in a DM thread shows once, as the
  thread, and replying in the thread clears it. Threads in group DMs get a readable name.
- **First public release.**

## Install

Needs macOS 13 or later and the Xcode Command Line Tools (`xcode-select --install`). You
don't need an Apple developer account.

### Before you build: set your company's values (required)

Focus has two company-wide settings that are built into the app. **Both are empty in this
repository, and you must fill them in before running `make install`.** Without them,
Settings will say Jira or Slack "isn't set up in this build".

Fill in the two `<string>` values in `Resources/Org.plist`, or (better, if you use git)
copy it to `Resources/Org.local.plist` and fill that in. The local file is ignored by git
and used instead when it exists, so your values never get committed:

```xml
<key>JiraSite</key>
<string>https://yourcompany.atlassian.net</string>     <!-- your Jira Cloud address -->
<key>SlackClientID</key>
<string>1234567890.1234567890</string>                  <!-- your company's Focus Slack app -->
```

- **`JiraSite`:** the address you use for Jira, with no trailing slash.
- **`SlackClientID`:** the Client ID of your company's own Focus Slack app. Someone creates
  that app once for everyone, using `slack-app-manifest.yaml`. See
  [Using Focus at another company](#using-focus-at-another-company-or-another-slack-workspace)
  for the steps. Leave it empty to use Focus without Slack.

Neither value is a secret. **Don't** put a Slack Client Secret, Signing Secret, or any
token in this file.

Then build:

```sh
cd focus
make install        # builds Focus.app into ~/Applications and `focus` into ~/.local/bin
```

`make install` warns you if either value is still empty, and opens Focus when it finishes.

`make install` opens Focus when it finishes. The crosshair icon in the menubar opens
Settings.

### Starting Focus

- **At login:** Focus turns on **Open at login** the first time it runs, so it starts with
  your Mac. Turn it off in Settings → General → Panel, or in System Settings → General →
  Login Items. macOS may show a "login item added" notice the first time.
- **By hand:** press Cmd+Space and type **Focus**. The app is installed in the
  Applications folder inside your home folder (`~/Applications`), not the system
  Applications folder, so it doesn't need an admin password. In Finder, use
  Go → Home → Applications.
- Focus lives in the menubar and has no Dock icon. To show or hide the panel, press
  **⌃⌥F** (Control-Option-F) from any app, middle-click the crosshair icon, or click it
  and choose Show / Hide Focus.

- **Jira:** turn on "Show my Jira tickets", enter your email and an Atlassian API token
  (Settings has a link to create one), then click Connect Jira. The token is stored in your
  Keychain.
- **Slack:** turn on "Show my Slack messages" and click Connect Slack, then sign in and
  click Allow in the browser. Focus only reads; it never posts.

macOS may ask once whether Focus can use its Keychain item. Click Always Allow. Because the
app is built locally, it asks again after each rebuild.

## Using the queue

- **Click** an item to open it in Jira or Slack.
- **Right-click** a task and choose **Edit** to change its text or time, or to group tasks
  (see [Task groups](docs/WHAT-SHOWS-UP.md#task-groups)).
- **Drag** an item to reorder it (drag the header or bottom bar to move the panel).
- **Hover** over an item for **Skip** (send it to the back of the line) and **Dismiss**
  (hide it until someone posts something new). Tasks get **Done** instead of Dismiss.
- **Add a task** with **+ Add** at the bottom, or click the panel and press Return.
  Writing "by 5pm", "in 30 min", "tomorrow at 10am" or "on Wednesday" sets a deadline.
- Slack items clear when you reply or react with an emoji. Jira tickets clear when you
  comment, and come back at the start of your next workday if nothing else has happened.
- **Why did something show up, or not?** [docs/WHAT-SHOWS-UP.md](docs/WHAT-SHOWS-UP.md)
  has every rule for Jira and Slack, plus an FAQ.
- **Settings → Try it** runs every behavior on demo items, so you can see what each one
  looks like without waiting for it to happen for real.

From the terminal: `focus list`, `focus add "call Sam by 3pm"`, `focus done <id>`,
`focus dismiss <id>`. Run `focus help` for the rest.

## How Focus's Slack access works

People sometimes read the permission list on the Focus Slack app ("View messages in a
user's direct messages", and so on) as access to everyone's messages. It isn't.

**The Slack app is only a registration.** It has a name, a list of permissions it may ask
for, and a sign-in address. On its own it can read nothing. It has no bot, no server, and
no shared key.

**Access only exists when a person clicks Connect Slack, then Allow.** At that moment Slack
creates a token for *that person*:

- It acts as them, so it can read only what they can already read in Slack: their own DMs
  and group DMs, private channels they're in, public channels, and their own search.
- It comes straight back to Focus on their own Mac and is stored in their macOS Keychain.
  It never passes through the app's creator or any server.
- Every person who connects gets a separate token. Nobody shares one.

"A user's direct messages" in the permission list means **the user who clicked Allow**. It
doesn't mean everyone in the workspace.

**What this means in practice:**

- You can't read anyone else's messages through Focus, and they can't read yours. Whoever
  created the Slack app has no special access either.
- Focus only reads. It has no permission to post, react, edit or delete.
- Your token is used only by Focus on your Mac, which talks only to `slack.com` (and your
  Jira site). You can check this in the source: `grep -rhoE 'https?://[a-zA-Z0-9.:-]+' Sources | sort -u`.
- **Disconnect** in Settings revokes your token at Slack and deletes it from your Mac. Slack
  admins can also see and revoke authorizations.

**The one thing to be careful about:** Focus runs as you, so build it only from this
repository, not from a copy someone sends you. A modified build could misuse your own
token, just as any app you sign into could.

## Using Focus at another company (or another Slack workspace)

Two company-wide values are built into the app when you run `make install`. They live in
[`Resources/Org.plist`](Resources/Org.plist):

| Key             | What it is                                    | Example                             |
|-----------------|-----------------------------------------------|-------------------------------------|
| `JiraSite`      | Your Jira Cloud site                          | `https://yourcompany.atlassian.net` |
| `SlackClientID` | The Client ID of your company's Focus Slack app | `1234567890.1234567890`           |

Neither value is secret. Users never see or edit them; one person sets them up for everyone.

### 1. Point Focus at your Jira

Open `Resources/Org.plist` and replace the `JiraSite` value:

```xml
<key>JiraSite</key>
<string>https://yourcompany.atlassian.net</string>
```

This is your Jira Cloud site with no trailing slash. Each person still enters their own
email and API token in Settings.

### 2. Create your own Focus Slack app (optional)

Slack apps belong to one workspace or organization, so another workspace needs its own
copy. Someone with permission to create apps does this once:

1. Go to https://api.slack.com/apps, click **Create New App**, choose **From a manifest**,
   and pick your workspace.
2. Paste this manifest. It's also in the repo as
   [`slack-app-manifest.yaml`](slack-app-manifest.yaml).

   ```yaml
   display_information:
     name: Focus
   oauth_config:
     redirect_urls:
       - http://localhost:53682/slack/callback
     scopes:
       user:
         - search:read
         - im:read
         - im:history
         - mpim:read
         - mpim:history
         - channels:history
         - groups:history
         - users:read
         - usergroups:read
     pkce_enabled: true
   settings:
     org_deploy_enabled: false
     socket_mode_enabled: false
     token_rotation_enabled: true
   ```

   - Every scope is a **user** scope and read-only. There's no bot, and Focus never posts.
   - `pkce_enabled` lets a desktop app sign in without a client secret. Turning it on can't
     be undone, and that's expected.
   - Keep the redirect URL exactly as written. Focus waits for it on this Mac only, during
     sign-in.
3. Open the app's **Basic Information** page and copy the **Client ID**. It looks like
   `1234567890.1234567890`. Put it in `Resources/Org.plist`:

   ```xml
   <key>SlackClientID</key>
   <string>1234567890.1234567890</string>
   ```

   **Don't** copy the Client Secret or the Signing Secret (the long hex values). Focus
   never needs them, and they shouldn't go anywhere. If you paste one somewhere by
   mistake, regenerate it on the same page.
4. The first person to click Connect Slack may see "Request to install". Your Slack admins
   approve the scopes once, and some organizations approve automatically. After that,
   anyone in the workspace can connect. Adding scopes later means another approval, so
   keep the manifest as it is.

To build without Slack, leave `SlackClientID` empty. The Slack section in Settings will
say it isn't set up.

### 3. Build

```sh
make install
```

You can also set the values on the command line instead of editing the file:

```sh
make install JIRA_SITE=https://yourcompany.atlassian.net SLACK_CLIENT_ID=1234567890.1234567890
```

To check what went into a build:

```sh
/usr/libexec/PlistBuddy -c Print ~/Applications/Focus.app/Contents/Resources/Org.plist
```

## Development

```sh
make build     # compile
make test      # unit tests (works with the Command Line Tools only)
make test FILTER=name   # just the matching tests
make install   # build the app bundle and install it
make hooks     # once per clone: run the tests before every git push
```

**Every bug fix comes with a test that fails without the fix.** Check it by undoing the fix
and running that test. `Tests/FocusCoreTests/FakeNet.swift` answers Jira and Slack requests
with canned JSON, so a sync can be tested exactly as it went wrong: see `JiraSyncTests` and
`SlackSyncTests`. Decisions the app makes around a sync live in `SyncGuards`, outside the
app target, so they can be tested too.
