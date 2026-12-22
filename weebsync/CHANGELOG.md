# Changelog

## 2026.12.1

WeebSync [`641269b`](https://github.com/ZSleyer/WeebSync/commit/641269bf72ed1c02455ca18842d1b1385b96af73)

- fix(files): keep the folder in view when it is picked from "this folder"
- fix(files): show the start of a long folder name in the path strip
- fix(files): keep picks, renames and "show files" from vanishing without effect
- fix(watches): keep the watch form from saving early or dropping input
- fix(transfers): make the queue's actions reachable in the phone sheet
- fix(settings): keep setup input and report actions that failed silently
- fix(player): stop taps in player, reader and renamer from going nowhere
- feat(transfers): split the transfers into active and history
- feat(design-system): put explanations behind a question mark
- fix(design-system): keep help, menus and segments in place
- feat(settings): shorten the settings and sort them by what they are for
- feat(transfers): show the transfers as one flat list
- feat(files,discover): simplify the lists, renaming and the search
- fix(watches,player): make calendar rows readable and quiet the player
- fix(matching): list only the matches of the opened source
- fix(push): say so when the service worker cannot start
- fix(trash): undo the copy that was trashed, under its own name
- build(deps): bump swaggo/swag to 2.0.0-rc6
- build(deps-dev): bump jsdom to 31.3.0
- build(deps-dev): bump the dev group with 4 updates
- chore(licenses): update the third-party license inventory

## 2026.12.0

WeebSync [`db4d13c`](https://github.com/ZSleyer/WeebSync/commit/db4d13c4e472c015288c69aeec66e6b3a3640a69)

- build(deps-dev): bump playwright in /tools/ui-audit in the audit group (#112)
- build(deps-dev): bump @testing-library/jest-dom in /frontend
- build(deps): bump distroless/cc-debian13 from `e8343d4` to `d3060f1`
- fix(discover): close the gap above the sticky sections strip on phones
- build(deps): resolve node-gyp 13.2.0 to move tar to 8.x
- build(deps): bump semver to 7.8.6 for GHSA-rfgr-cjwv-66j6
- build(deps): bump Go to 1.26.12 and the build image to 1.27.5
- chore(licenses): record the Go 1.27.5 build toolchain in the inventory
- build(deps-dev): bump the dev group across 1 directory with 8 updates
- build(deps): bump actions/setup-node (#121)
- build(deps): bump lockfile-lint (#116)
- build(deps): bump the prod group across 1 directory with 5 updates
- build(deps): bump the go group across 1 directory with 7 updates (#124)
- chore(licenses): update the third-party license inventory
- Merge #126: bump the prod group with 5 updates
- Merge #125: bump the dev group with 8 updates
- Merge #119: bump @testing-library/jest-dom to 8.0.0
- style(lint): mark the deliberate patterns the oxlint 1.97 React rules flag
- build(deps-dev): keep jsdom at 31.0.1
- chore(licenses): update the third-party license inventory

## 2026.11.2

WeebSync [`406e3f4`](https://github.com/ZSleyer/WeebSync/commit/406e3f4f1ac46c4b216b87b0208b743d1d291e3a)

## 2026.11.1.30

WeebSync [`406e3f4`](https://github.com/ZSleyer/WeebSync/commit/406e3f4f1ac46c4b216b87b0208b743d1d291e3a)

- build(deps): bump debian from `a29215f` to `a72b443`
- build(deps): bump docker/login-action
- build(deps): bump jassub in /frontend in the prod group
- build(deps): bump react-i18next from 17.1.11 to 18.0.1 in /frontend
- fix(licenses): accept jassub 2.5.37 under the same notices
- build(deps): bump i18next from 26.7.1 to 27.0.1 in /frontend
- build(deps-dev): bump jsdom from 30.1.3 to 31.0.0 in /frontend
- fix(series): do not scroll the page into view when it takes focus
- build(deps): bump distroless/cc-debian13 from `809d04a` to `dac90a2`
- build(deps): bump node from `40cd011` to `6bd9ab4`
- build(deps): bump the go group in /backend with 2 updates
- build(deps-dev): bump the dev group in /frontend with 5 updates
- build(deps): bump the prod group in /frontend with 3 updates
- chore(licenses): regenerate the inventory for the November 23 updates
- feat(ai): cap my_watches, airing and series_seasons results
- fix(series): wait for a form's history step before leaving the page
- fix(ai): address German users informally and stop false claims
- feat(ai): run a recognised intent as a fixed tool chain
- chore(api): regenerate TS types for the chat intent
- fix(ai): harden the intent router after review
- fix(ai): never offer another work under the requested title
- Merge the assistant intent router
- build(deps): bump distroless/cc-debian13 from `dac90a2` to `e8343d4` (#103)
- build(deps): bump the actions group with 2 updates (#105)
- build(deps): bump golang from `0a5f7fe` to `70bd7dd` (#106)
- build(deps): bump modernc.org/sqlite from 1.62.0 to 1.63.0 in /backend in the go group across 1 directory (#109)
- build(deps-dev): bump the dev group across 1 directory with 3 updates (#110)
- build(deps): bump the prod group across 1 directory with 6 updates (#111)
- fix(licenses): accept jassub 2.5.38 under the same notices
- chore(licenses): update the third-party license inventory

## 2026.11.1.1

WeebSync [`6170e2d`](https://github.com/ZSleyer/WeebSync/commit/6170e2dc98edc6acb303934fa7a25f07bb3cb8d6)

Add-on:

- fix: rewrite the user's ids in place so AppArmor lets the uid option work

## 2026.11.1

WeebSync [`6170e2d`](https://github.com/ZSleyer/WeebSync/commit/6170e2dc98edc6acb303934fa7a25f07bb3cb8d6)

Add-on:

- feat: options uid and gid to run as the media share's owner

## 2026.11.0.30

WeebSync [`6170e2d`](https://github.com/ZSleyer/WeebSync/commit/6170e2dc98edc6acb303934fa7a25f07bb3cb8d6)

- fix(files): keep the phone action bar inside its card
- fix(player): copy the root style into the PiP window through the CSSOM
- fix(security): refuse inline style attributes in the CSP
- fix(local): answer localExists from the folder cache
- test(player): give the scrollTop setter stub a block body
- build(deps): bump distroless/cc-debian13 from `d74d144` to `58e12be`
- build(deps): bump the go group in /backend with 2 updates
- build(deps): bump docker/login-action
- build(deps): bump the prod group in /frontend with 7 updates
- build(deps-dev): bump the dev group in /frontend with 3 updates
- fix(licenses): accept jassub 2.5.23, libass 0.17.5 under the same notices
- chore(licenses): update the third-party license inventory
- build(deps): bump the prod group across 1 directory with 2 updates
- build(deps-dev): bump oxfmt
- chore(licenses): update the third-party license inventory
- build(deps): bump react-router
- chore(licenses): update the third-party license inventory
- build(deps): go 1.26.11 and golang 1.27.4 for the net/http fix
- build(deps): bump distroless/cc-debian13 from `58e12be` to `e1f5543`
- build(deps): bump the go group in /backend with 2 updates
- build(deps-dev): bump @types/node in /frontend in the dev group
- build(deps): bump the prod group in /frontend with 6 updates
- test(auth): parse the logout token as a compact JWS
- chore(licenses): update the third-party license inventory
- build(deps): bump distroless/cc-debian13 from `e1f5543` to `809d04a`
- build(deps): bump the go group across 1 directory with 4 updates
- build(deps): bump the prod group across 1 directory with 5 updates
- build(deps-dev): bump the dev group across 1 directory with 5 updates
- fix(needs): number the rows without a counter mutated during render
- fix(licenses): accept jassub 2.5.36 under the same notices

Add-on:

- feat: follow the stable release again instead of :dev [skip ci]

## 2026.11.0.17.1

WeebSync [`65d4f39`](https://github.com/ZSleyer/WeebSync/commit/65d4f398133cec50064cafc96fe57fdcdbf92262)

Add-on:

- Merge pull request #2 from ZSleyer/feat/prebuilt-image

## 2026.11.0.17

WeebSync [`65d4f39`](https://github.com/ZSleyer/WeebSync/commit/65d4f398133cec50064cafc96fe57fdcdbf92262)

Add-on:

- Ship a prebuilt add-on image versioned after WeebSync, with changelog and image cleanup

