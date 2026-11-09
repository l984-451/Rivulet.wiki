Profiles in Rivulet are your Plex Home users. Switch between them from the sidebar, protect them with a PIN, and optionally have Rivulet ask who is watching every time it opens.

Jellyfin and Emby have no profile switching in Rivulet. You sign in as one user on each, and that is who you are on those servers.

## Setting up Plex Home users

Create and edit Plex Home users in Plex itself, at plex.tv or in the Plex app. Rivulet does not create, rename or delete them. It reads the list of users on your account after you sign in. See [Connecting Plex](Connecting-Plex).

Each user gets their own Continue Watching, watched state and Watchlist from Plex. Rivulet also keeps these per profile: Home rows and the hero, the sidebar libraries and their order, library sorting and view, and your audio and subtitle language. Each profile sees the Plex servers that Plex gives that profile.

## Switching profiles on Apple TV

The profile row sits at the top of the sidebar. It shows the avatar and the first name of whoever is signed in. It only takes focus when your account has more than one profile.

1. Open the sidebar and select the profile row.
2. A panel shows every profile's avatar. A check mark marks the current one.
3. Select a profile.

A profile with a PIN shows a padlock on its avatar. If Rivulet has your PIN saved for it, the padlock is open and green.

Switching goes to Home with the sidebar closed, the way the Apple TV app does it. Selecting the profile you are already on closes the panel.

## PINs

A protected profile asks for its four-digit PIN with an on-screen keypad. The fourth digit submits. A wrong PIN says "Incorrect PIN. Please try again."

The keypad has a **Remember PIN** switch, off by default (it is off by default on iPhone, iPad and Mac too). Turn it on and Rivulet keeps that PIN in this Apple TV's keychain. The profile then opens without asking.

- If Plex later rejects a saved PIN, Rivulet deletes it and asks again with "Saved PIN is no longer valid. Please enter your PIN."
- Signing out of Plex removes every saved PIN.
- There is no setting for forgetting a single PIN. Signing out and back in clears them all.

## Profile Picker on Launch

Settings > Appearance > **Profile Picker on Launch** is a toggle, off by default. Turn it on and Rivulet shows "Who's Watching?" with "Select a profile to continue" each time it opens. It also comes back when you return to Rivulet after 30 seconds or more away, in another app or on the screensaver.

This is a hard gate. Home, What's New and any link that opened Rivulet wait behind it. Menu does not close it. You have to pick a profile. If the profile list does not load, a **Try Again** button appears.

Even with the toggle off, the picker appears when Rivulet cannot let the saved profile in. That happens when the profile now needs a PIN you did not save, or when it no longer exists on the account.

The toggle only matters with more than one profile.

## Managed profiles and owner-only settings

A managed profile is a Plex Home user with restrictions, like a child profile. Plex decides what it can watch. Rivulet also hides the settings that belong to the account owner, so the profile cannot change servers or sources:

- Servers, which covers Plex server choice, Jellyfin and Emby, and Sign Out
- Live TV sources
- Content Filtering
- Profile Picker on Launch
- iCloud Sync

A managed profile does not see Jellyfin or Emby servers on Home. If Plex limits what the profile may watch, Rivulet also withholds IPTV Live TV sources, because they carry no ratings.

The content filter button in the player is also hidden for managed profiles. See [Content Filtering](Content-Filtering).

To change any of this, switch back to the owner's profile.

## iPhone, iPad and Mac

- **iPhone and iPad:** Account > **Switch Profile** appears when you have more than one profile. The picker is a grid of avatars. A protected profile asks for its PIN in a sheet with a **Remember PIN** switch. The PIN goes in this device's keychain. If you signed in but content is waiting on a profile choice, the Home screen shows "Who's Watching?" with a **Choose Profile** button.
- **Mac:** Settings > Account > Profile > **Switch Profile…**. The PIN sheet says "Remember PIN on this Mac".
- **Profile Picker on Launch** is an Apple TV setting. The iPhone, iPad and Mac apps do not have it.
- Managed profiles hide the owner-only settings there too. Servers, sign-out, Live TV sources and iCloud Sync are the owner's.

See [iPhone and iPad](iPhone-and-iPad) and [Mac](Mac).

## What does not exist yet

- Tying a Plex user to an Apple TV user profile, so Rivulet switches by itself. It has been requested on GitHub, and it is not built.
- Several users on one Jellyfin or Emby server. Also requested.

If a profile switch gives you trouble, see [Troubleshooting](Troubleshooting).
