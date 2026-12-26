# Changelog

All notable changes to ElBee Player for Android are listed here, newest first.

<!-- Each release adds an entry at the top, written to /Users/Shared/Claude/ElBee-review/brand/WRITING-STANDARD.md. Rules:
"## v0.1.0: Theme (11 November 2026)", then one opening sentence (30 words or fewer) that stands on its own, then,
when true, "Your settings and playlists are all kept: none was renamed or reset.", then "### In short" (3 to 6 bullets,
each "New:", "Improved:" or "Fixed:" plus 15 everyday words or fewer, no full stop), then "### New", "### Improved" and
"### Fixed" in that order, each bullet "- **Name that says what changed:** a whole sentence." TV bullets first, then phone
and tablet, then both. Everyday UK English; no internal names, real film, channel or service names, or one-country
examples; menus as Settings › General › Updates; numbers with separators. Nothing a viewer can't notice.
"### In short" is the update prompt's text and the Play "What's new"; scripts/release_notes.py refuses an entry without it. -->

## v0.6.0: A New Player (26 December 2026)

The player has a new look on TVs, phones and tablets, shows when you're behind live, and starts a channel again by itself when your internet comes back.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: a redesigned player on TVs, phones and tablets
- New: Back to Live shows how far behind you are, and catches you up
- New: a live channel plays again by itself when your internet comes back
- Improved: on a TV, Home and Search keep words whole and the remote's place
- Improved: subtitles stay clear of the controls, menus and messages
- Fixed: Fixtures leaves out more old matches and repeats

### New

- **TV player:** the controls are laid out afresh, with Channels, Favourite and Feed on one side of Play and Subtitles, Audio Track and More on the other. Their menus open as small panels at the side, over a picture that is no longer dimmed, and Channels is a long list down the left. The button the remote is on is now the brightest thing on screen.
- **Phone and tablet player:** in Full Screen, Channels, Feed, Subtitles, Audio, Episodes and More open in a panel beside the picture. Upright, they open below it, so the picture stays in view. More has speed, picture fit and the sleep timer as rows of buttons.
- **Back to Live:** when you pause a live channel or fall behind, the red LIVE gives way to a grey button with the time behind, such as "−4:05 · LIVE". Choose it to watch the channel as it airs now.
- **Playing again after the internet drops:** when your device loses its network, a live channel or radio station you were playing keeps its last picture, says "No internet connection", and plays again at the live moment once the network is back.
- **Help when a channel keeps buffering:** if there is no other stream to switch to, the card now offers Check Connection, and Backup Address when your playlist has one it hasn't tried.

### Improved

- **TV Home with larger text:** headings, descriptions and the years under posters are shown whole.
- **TV Search:** Down goes to the first result, and Back from a film or series returns to the card you chose, however far along the row it is.
- **Long category names on a TV:** in Live TV, the TV Guide, Movies, Series and Locked Categories, a category name that doesn't fit scrolls when the remote is on it.
- **TV lists:** a long channel name ends in "…" until it moves, and rows grow with your text size.
- **TV History:** a channel's card widens so its time, and most names, are whole.
- **Phone Home on its side:** the buttons on the large banner stay clear of the mini-player.
- **Phone Home's top buttons:** Search, Settings and More are easier to read over a bright banner.
- **Phone category names:** in Live TV, a long category name is easier to read beside Favourites.
- **Phone mini-player:** its picture is the right shape, and the page ends above it instead of showing behind it.
- **Phone mini-player's picture:** it is larger while the phone is upright, and its corners follow the bar's on every page.
- **Dragging the phone player down:** the picture goes straight to its place in the mini-player, even if your finger strays to the side.
- **Phone player in split screen:** no button lies over another.
- **Subtitles:** they move clear of the controls, menus and messages, and keep their size. Picture subtitles keep their shape.
- **Pause while loading:** when a stream stops to load, the button still says Pause, and pressing it pauses.
- **More matches found:** a channel named for a match is found even when its name gives a day later in the week, a clock from another time zone or one team's name shortened. This needs Match Schedule Verification, in Settings › Live TV.
- **Matches with a past:** a live match is no longer left out because its description recalls an old season or a long wait for a win.
- **Live cup replays:** a cup tie played again is now shown when it is live, if the match schedule has the replay.

### Fixed

- **TV header in Movies and Series:** the category beside the title is always the one on the page.
- **Choosing another category:** in Live TV, the TV Guide and Radio, the category you choose opens at the top of its list instead of part of the way down. The category you started the playing channel from opens at that channel.
- **Changing text size on a phone:** changing the text size, display size or bold text while something plays leaves the player as it was. Before, it shrank to the mini-player or, on Live TV, stopped taking taps.
- **Stuck on Loading:** on some phones a channel could stay on Loading with no picture. It now starts.
- **Locked categories on a phone:** the player's Channels list no longer shows or plays a category that has locked again.
- **TV focus edge:** the amber edge around the item the remote is on is even all the way round on every TV.
- **Phone, Full Screen:** "Back on…" no longer shows a loading shape once the channel plays.
- **Phone, another stream:** the offer for a channel that keeps buffering waits until you close an open menu, whichever way up you hold the phone.
- **Phone, Episodes:** the season you chose stays chosen when you turn the phone.
- **Phone, Channels in the player:** the list follows Show Channel Numbers and Show Channel Logos.
- **Phone, two quick channel choices:** the last one plays, whichever list or button you used.
- **Last picture while reconnecting:** when a live channel reconnects, the mini-player in Search and every other view of the player keep the last picture instead of going black.
- **Fewer old matches in Fixtures:** matches from other days, old games shown again and channels that never say when their match is no longer stand among today's, and a match listed with its league's initials shows once.

### Known issues

- **Wi-Fi with no internet behind it:** if your device stays on Wi-Fi while the internet itself is down, the player can't tell. It tries for a while, then says the channel isn't coming through; choose Try Again.
- **A guide that names the wrong match:** when your provider's guide gives a channel the wrong match, Home and Fixtures show it on that channel too.
- **Women's and youth matches named by their clubs:** when a guide's title gives the two clubs without saying "Women" or the age group beside them, the match can still be shown as the men's, even when the title names a women's or youth competition.
- **A cup tie played again:** with Match Schedule Verification on, a live replay can still be missing if the match schedule has only the first game.
- **Some leagues depend on the channel's name:** women's football and some lower leagues show only when your guide or a channel's name gives both teams.
- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.5: Better Channels for Matches (22 December 2026)

Matches play from a broadcaster's channel before a team's own, more of them are found, and a live channel that keeps buffering can offer you another stream.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: a live channel that keeps buffering offers another stream of the same programme
- Improved: matches play from a broadcaster's channel before a team's own
- Improved: more matches are found, from guide descriptions and more of your channel lists
- Improved: Home and Fixtures are steadier while the guide is read and when a match ends
- Fixed: a match reminder is set for kick-off, not for the start of the build-up

### New

- **Another stream when a channel keeps buffering:** when a live channel stops to buffer three times within three minutes, or one stop drags on, a small card offers another feed of that channel, or another channel showing the same match. Choose Switch to change; Not Now (a cross on phones and tablets) keeps the channel. Left alone, the card goes after about 12 seconds and nothing changes. On a TV, the card says how to reach it: OK, then Up (twice on a channel with catch-up). With nothing to switch to, no card appears.

### Improved

- **Broadcasters before teams' own channels:** when both are showing a match, the broadcaster's channel now plays first, even if the team's own is a favourite or has a sharper picture. The team's channel is still there under Watch On. Channels from your own country still come before those from others.
- **More matches found:** an evening of live sport is now matched to its game when the guide's description names both teams, even if its title doesn't. This needs Match Schedule Verification, in Settings › Live TV.
- **Sports channels in other lists:** sports channels kept in a list with a general name, such as "4K UHD", are now checked for matches too.
- **Steadier Fixtures:** the list, the day you chose and your place in it stay put while the guide is read again. If the guide can't be read, Fixtures no longer says there are no matches.
- **Switching playlist:** the app stops loading the old playlist's matches before it opens the new one, so the two don't compete for your connection.

### Fixed

- **TV Home when a match ends:** if the match you're on finishes and leaves Home, the highlight moves to what comes next instead of getting lost.
- **Match reminders:** Remind Me on a match is now set for kick-off, not for the start of the programme's build-up.
- **Women's and youth competitions:** a programme whose title gives only a women's or youth competition is no longer shown as a men's match.
- **Locked and hidden categories:** a match from a category you have just locked or hidden no longer shows on Home for a moment the next time the app opens.

### Also new in 0.5.4

Version 0.5.4 came out two days before this one, so its changes are here too.

- **Matches appear sooner:** Home and Fixtures show their first matches a few seconds earlier after the app opens.
- **Matches on both teams' own channels:** the home team's channel plays before the away team's, unless the away team's is one of your favourites.
- **A channel whose guide is hours out:** its matches show at the right time on Home and in Fixtures. This needs Match Schedule Verification, in Settings › Live TV.
- **The same match twice:** a repeat that starts soon after a match has finished no longer gets a place of its own.
- **Sports channels that went missing:** channels and categories with a league's initials are no longer hidden as another country's.

### Known issues

- **A guide that names the wrong match:** when your provider's guide gives a channel the wrong match, Home and Fixtures show it on that channel too.
- **Women's and youth matches named by their clubs:** when a guide's title gives the two clubs without saying "Women" or the age group beside them, the match can still be shown as the men's, even when the title names a women's or youth competition.
- **Some leagues depend on the channel's name:** women's football and some lower leagues show only when your guide or a channel's name gives both teams.
- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.4: Quicker, Truer Fixtures (20 December 2026)

Matches appear sooner after you open ElBee Player, at the right time and on the channel most likely to be showing them.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Improved: matches appear sooner on Home and in Fixtures
- Fixed: a match on both teams' own channels now plays the home team's
- Fixed: matches show at the right time when one channel's guide is hours out
- Fixed: the same match no longer shows twice for a late guide or a repeat
- Fixed: sports channels with a league's initials are no longer hidden as another country's

### Improved

- **Matches appear sooner:** Home and Fixtures show their first matches a few seconds earlier after the app opens, and those on teams' own channels come with them instead of later.

### Fixed

- **Matches on both teams' own channels:** the home team's channel now plays first, unless the away team's is one of your favourites. A channel comes last while another of its club's teams is playing, as it may be showing that match instead.
- **A channel whose guide is hours out:** its matches now show at the right time on Home and in Fixtures, even when your other channels' guides are correct. This needs Match Schedule Verification, in Settings › Live TV. The TV Guide still shows your provider's times.
- **The same match twice:** a repeat that starts soon after a match has finished no longer gets a place of its own.
- **Sports channels that went missing:** some leagues share their initials with a country or language, so their channels and categories could be hidden when only some languages were ticked in Settings › Playlists › Show Content In. They are now kept, and come back the next time your playlist refreshes.

### Also new in 0.5.3 and 0.5.2

Both came out the day before this version, so their changes are here too.

- **Your leagues first:** within a sport, Fixtures lists your own country's leagues first, starting with the top one. This follows your Preferred Country and needs Match Schedule Verification, in Settings › Live TV.
- **Teams' own channels:** a team's channel is matched to its game however the name is written: with a league's short name, a number or a tag before the team, with "TV" after it, or with full stops in the club's name.
- **More matches found:** matches are also read from channels named with two teams and a dash, and from guide descriptions that name both teams.
- **Lists named for a league:** a category called only by a league's name now counts as sport.
- **First team against under-21s or reserves:** the first team's own channel is now matched to the game.
- **Fixtures opens at the top:** the list no longer starts part-way down the day while its matches load.
- **Easier to read:** team and channel names are shorter, and channel logos in Fixtures are larger.
- **Tidier Fixtures:** on phone and tablet, "On now" sits under the start time, and matches with no competition named come last in their sport.
- **Repeats after the matches:** an entry that names only a competition is left out when it starts after all of that day's matches have finished, unless the guide says it is live.

### Known issues

- **A guide that names the wrong match:** when your provider's guide gives a channel the wrong match, Home and Fixtures show it on that channel too.
- **Some leagues depend on the channel's name:** women's football and some lower leagues show only when your guide or a channel's name gives both teams.
- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.3: Fixtures That Were Missing (19 December 2026)

Fixtures now finds many matches it was leaving out, and opens at the top of the day.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Fixed: matches on teams' own channels are found however the channel's name is written
- Fixed: channel lists named only for a league now count as sport
- Fixed: Fixtures opens at the top of the day, not part-way down
- Fixed: a first team's match against an under-21 side is found

### Fixed

- **Channels named after a team:** a team's own channel is now matched to its game when a league's short name comes before the team, with or without a number or colon, and when "TV" comes after it.
- **Lists named for a league:** a category called only by a league's name, such as "League One", now counts as sport, so its channels can show matches on Home and in Fixtures.
- **Fixtures opening part-way down:** on TV, phone and tablet, the list stays at the top while the day's matches load, so the first leagues are no longer hidden above the screen.
- **First team against under-21s or reserves:** the first team's own channel is now matched to the game.
- **One club written two ways:** a club whose name has full stops in one place and none in another, such as "F.C." and "FC", is now treated as one team.

### Also new in 0.5.2

Version 0.5.2 came out earlier the same day, so its changes are here too.

- **Your leagues first:** within a sport, Fixtures lists your own country's leagues first, starting with the top one. This follows your Preferred Country and needs Match Schedule Verification, in Settings › Live TV.
- **More matches found:** matches are also read from channels named with two teams and a dash, and from guide descriptions that name both teams.
- **Shorter names:** team names no longer end in "FC" or "AFC", and channel names on sport cards and in Fixtures drop the country and list tags before them.
- **Larger logos:** channel logos in Fixtures are bigger and easier to make out.
- **Tidier Fixtures:** on phone and tablet, "On now" sits under the start time, and matches with no competition named come last in their sport.
- **Repeats after the matches:** an entry that names only a competition is left out when it starts after all of that day's matches have finished, unless the guide says it is live.

### Known issues

- **Some leagues depend on the channel's name:** women's football and some lower leagues show only when your guide or a channel's name gives both teams.
- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.2: More Matches, Better Sorted (19 December 2026)

Fixtures finds more of the matches your channels are showing, and lists your own country's leagues first.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: your own country's leagues come first in Fixtures, top league first
- Improved: more matches are found from channel names and guide descriptions
- Improved: team and channel names are shorter and easier to read
- Improved: channel logos in Fixtures are larger
- Fixed: more repeats shown after the day's matches are left out

### New

- **Your leagues first:** within a sport, Fixtures lists your own country's leagues first, starting with the top one. This follows your Preferred Country and needs Match Schedule Verification, in Settings › Live TV.

### Improved

- **Phone and tablet Fixtures:** "On now" sits under the start time instead of on a line of its own.
- **Channels named after a team:** a team's own channel is matched to its game in more cases, such as when a league's name or a short tag comes before the team.
- **Channels named after a match:** a channel named with two teams and a dash is matched to their game, and a channel with its own TV guide can now be matched by its name too.
- **Guide entries that name only a competition:** when the description names both teams, Home and Fixtures show the match instead of just the competition.
- **Matches with no competition named:** these now come last in their sport, under a heading such as "More Football".
- **Shorter names:** team names no longer end in "FC" or "AFC", and channel names on sport cards and in Fixtures drop the country and list tags before them.
- **Larger logos:** channel logos in Fixtures are bigger and easier to make out.

### Fixed

- **Repeats after the matches:** an entry that names only a competition is left out when it starts after all of that day's matches have finished, unless the guide says it is live.

### Known issues

- **Some leagues are not in the match schedule yet:** their matches show only when your guide or a channel's name gives both teams.
- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.1: Up Next That Waits (18 December 2026)

Up Next now waits for the real end credits before it offers the next episode, and matches on general channels in more languages can show.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: Detect End Credits can be turned off in Settings › Playback
- Improved: Up Next waits for real end credits and counts down for longer
- Improved: matches on general channels in more languages can show on Home
- Fixed: the update window's buttons on TV are no longer cut off
- Fixed: leaving the TV player after a stream fails clears Now Playing

### New

- **Detect End Credits:** a new switch in Settings › Playback stops ElBee Player looking for end credits, so Up Next shows only in an episode's last 30 seconds.

### Improved

- **Sport cards on TV:** "Build-up ·" stays on one line with its time, and long titles no longer run into the channel logo or the progress bar.
- **Up Next at the credits:** Up Next looks for end credits only near the very end of an episode, ignores black bars around the picture, and waits for 8 seconds of credits before it shows.
- **Up Next countdown:** the countdown now lasts 10 seconds, holds while you pause, stops if you go back, and goes away if the story carries on after the credits.
- **Without end credits:** Up Next shows in an episode's last 30 seconds, and the next episode starts only in its final 5 seconds.
- **Matches in more languages:** films, news, children's programmes and documentaries on general channels are now recognised in more languages, so more of their matches can show on Home and in Fixtures.
- **Matches that mention past seasons:** a live match is no longer left out because its description mentions an earlier year.

### Fixed

- **Update window on TV:** its buttons are no longer cut off at the bottom when the notes are long.
- **After a failed stream on TV:** leaving the player clears Now Playing from the top of the screen.
- **Arabic on TV:** channel initials in Arabic are no longer cut off on sport cards.
- **Numbered channels:** a channel whose name ends in a number word, such as "Two", is no longer counted as its main channel when the sport row picks general channels.

### Known issues

- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.5.0: Favourites That Follow (17 December 2026)

ElBee Player keeps your favourites on the right channels when your provider renumbers them, and shows more of your matches on Home and in Fixtures.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: favourites follow a channel, film or series your provider has renumbered
- New: matches on your country's general channels can show on Home and in Fixtures
- Improved: the sport row is there at once when you come back to Home
- Improved: matches come before other sport programmes on Home
- Fixed: an empty list from your provider no longer removes your films, series or channels
- Fixed: TV Guide, Radio and Series no longer go blank after a refresh

### New

- **Favourites that follow:** when your provider gives a channel, film or series a new number, your favourite moves with it. If ElBee Player can't be sure which one it is, the favourite stays as it was.
- **Matches on general channels:** Home and Fixtures now look at some of your country's general channels too, not only its sports channels. Some of these cards may name only the competition.

### Improved

- **Back to Home:** the sport row shows its last matches straight away while it looks for new ones, and so does Fixtures.
- **Matches first:** on Home's sport row, matches take their places ahead of other sport programmes that may not be live.
- **Fixtures while guides arrive:** Fixtures finishes reading and shows your matches, even while more of your guide is still coming in.

### Fixed

- **TV Home:** the top of Home describes the right card when a new row arrives above it.
- **Empty lists:** if your provider sends an empty list of channels, films or series, ElBee Player keeps what you had. It is removed only if the list stays empty for a week.
- **After a refresh:** TV Guide, Radio and Series show the new list by themselves, without being reopened.
- **Programmes about sport:** sport films and history programmes are now much less likely to show among your matches.
- **After midnight:** the sport row is headed Today until 5 am, not This Evening.

### Known issues

- **Favourites with the same name:** if a favourite channel disappears and another country's channel with the same name takes its number, the favourite plays that channel until yours returns.

## v0.4.9: Favourites That Stay Put (16 December 2026)

ElBee Player brings back favourites that an update hid because of their language, puts your country's main sports first and makes Home and Back work better on a TV.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Fixed: favourites hidden by a language change after an update show again
- Improved: Fixtures puts your country's main sports first and marks what's on now
- Improved: on a TV, Home opens at the top
- Improved: on a TV, press Back twice to leave the player
- New: on a phone, add a favourite from a channel's long-press menu
- Fixed: a VPN on Wi-Fi no longer brings up the data charge question

### New

- **Phone channel menu:** hold a channel on Live TV or Favourites to choose Add to Favourites or Remove from Favourites.
- **On now in Fixtures:** matches your guide has on now come first in each sport and say On now. LIVE is still kept for matches that are confirmed as live.
- **Sport in more alphabets:** sports, live matches and repeats are recognised in guides and categories written in Arabic, Hebrew, Cyrillic, Greek, Chinese, Japanese, Korean and several other scripts.

### Improved

- **TV Home:** Home opens at its first row, with Continue Watching further down, and goes back to the top when you return from another page.
- **Leaving the TV player:** a second press of Back within about five seconds leaves the player, even if the controls have hidden.
- **TV sport cards:** when a card has no team names, the top of Home shows your guide's own words about it.
- **TV tips:** Left now closes a first-run tip, as Back does.
- **Fixtures order:** your country's main sports come first, and matches with no known sport come last under Other.
- **My Country:** Fixtures leaves out channels made for another region, unless the channel is one of your favourites.
- **Sport row:** Home looks at more of your channels for today's matches, and cards that say only Sport come last.

### Fixed

- **TV player errors:** one press of Back leaves the player when a stream can't be played.
- **Back from the TV player:** Home returns to the card you opened, even when the stream was slow to start.
- **Phone match times:** times on Home and Fixtures are no longer cut off with large text or a 12-hour clock.
- **Favourites:** your favourites show even when their language isn't ticked in Show Content In. If an earlier update left some out of your playlist, ElBee Player downloads it once more by itself to bring them back.
- **Missing favourites:** a favourite your provider no longer lists stays on the Favourites page with its saved name, so you can choose whether to remove it.
- **Parental Controls:** a favourite in a locked category no longer gets a match card on Home or Fixtures.
- **Wi-Fi with a VPN:** ElBee Player looks at the connection under the VPN, so ordinary Wi-Fi isn't taken for mobile data. Mobile data always asks before an update.
- **Switching playlists:** the old copy of a playlist's library is removed straight away, even if you switch part-way through.

## v0.4.8: A Faster Home and Better Matches (15 December 2026)

ElBee Player fills Home much sooner, switches playlists faster and finds more of your matches, including on channels that show only one team.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Improved: Home fills in sooner, one row at a time
- Improved: the sport row is ready sooner after you switch playlist
- New: matches can show on a team's own channel, even without a guide
- Improved: LIVE shows only when your guide or the match schedule confirms it
- Improved: more sports, competitions and languages are recognised
- Fixed: on a TV, Home keeps your place while rows arrive

### New

- **Team channels:** when the match schedule lists a match and your playlist has a channel named after one of its teams, that channel can show the match on the sport row and Fixtures, or is added to the channels you can watch it on.

### Improved

- **Home:** each row shows as soon as it is ready instead of waiting for the others, and anything that can wait is done after Home and the sport row.
- **Switching playlists:** Home and the sport row are ready sooner after you make another playlist active.
- **Fixtures:** while your playlist is being refreshed, the page says it is loading instead of saying there are no fixtures.
- **LIVE on matches:** a match says LIVE only when the match schedule or your guide says so, so old matches shown overnight are no longer marked LIVE.
- **More matches found:** competitions listed without team names, race and fight sessions, and matches written in more languages now appear on the sport row and Fixtures.
- **Your country's matches:** when a category doesn't name its country, ElBee Player looks at its channels to tell, and My Country on Fixtures holds only channels known to be from your country.
- **Repeats and second legs:** the match schedule now goes back a week, so repeats are easier to tell from a real second match between the same teams.

### Fixed

- **TV Home:** the highlighted card stays highlighted and in view while other rows and the sport row arrive.
- **Categories and countries:** some categories were taken for another country's because of a short code in their name.

## v0.4.7: A Sharper Sport Row and Your Country First (15 December 2026)

ElBee Player checks tonight's football against a shared schedule, keeps Home to your own country and gives each playlist its own Guide Time Offset.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: the sport row checks football matches against a shared schedule
- New: Fixtures has buttons for today's sports and your country
- Improved: repeats and finished matches stay off the sport row
- Improved: with a Preferred Country set, Home keeps to it
- Improved: each playlist now has its own Guide Time Offset

### New

- **Match Schedule Verification:** the sport row and Fixtures check your guide's football matches against a schedule from elbeehq.com, so finished and postponed matches are left out and kick-off times are right. It is on by default in Settings › Live TV, and nothing about your playlists or channels is sent.
- **Fixtures buttons:** under the days, choose all sports or one of today's, and, when some matches are only on other countries' channels, My Country or All Countries.

### Improved

- **Repeats and highlights:** repeats, recordings and highlights are recognised in several languages, and a later showing of a match you could already have watched is left out.
- **One card for each match:** short slots are no longer mistaken for matches, and a finished match leaves the sport row when it ends.
- **Build-up and kick-off:** when your guide gives a kick-off time, the card says when the match starts and shows LIVE only from then; you can already watch the build-up.
- **Home keeps to your country:** with a Preferred Country, On Now, the banner and Recently Added keep to your country, your favourites, what you have watched and anything that names no country, adding nearby countries only when there is not enough; the sport row keeps to your country, your favourites and channels that name no country. Live TV, the TV Guide, Movies, Series and Search still show everything.
- **Guide Time Offset:** each playlist has its own, and ElBee Player can offer to set it, up to 12 hours either way, when the match schedule shows your guide is out.

## v0.4.6: Sleep Timer and Last Channel (14 December 2026)

ElBee Player adds a sleep timer, a way back to your last channel and marking films and episodes as watched, on TVs and phones.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: a sleep timer in More stops playing when you choose
- New: Last Channel takes you back to what you were watching before
- New: mark films, episodes and whole seasons as watched or unwatched
- New: a phone can send your settings along with a playlist
- Improved: on a TV, holding Left or Right moves through a film steadily
- Improved: on a TV, a channel that won't play says so more clearly

### New

- **Sleep Timer:** in the player's More, choose 15, 30, 45 or 60 minutes, or the end of the programme, film or episode; playing then stops and the player closes.
- **Last Channel:** in More, go back to the live channel you watched before, and again to return; on TVs it is also at the top of the channel list and on the remote's Last Channel key, if it has one.
- **Mark as Watched or Unwatched:** films, episodes and whole seasons can be marked from their page; hold OK or Menu on an episode on TVs, or hold the episode on phones.
- **Send your settings with a playlist:** Send to Another Device on phones has an Include my settings switch; the TV or phone receiving them asks before using them, and your PIN, locks, favourites and history are never sent.
- **Forget Viewing History:** Settings › General › Reset clears History, Continue Watching, watched marks and the teams Home has learnt, for every playlist, and keeps your favourites, followed teams, playlists and settings.

### Improved

- **Holding Left or Right on TVs:** moving through a film now speeds up with how long you hold, not how quickly your remote repeats, and works the same when the controls are hidden.
- **"This channel isn't playing" on TVs:** when a channel does not arrive, a clear card offers Try Again and other choices, and the arrow keys stay on those buttons instead of changing channel.

### Fixed

- **First-time tip on TVs:** the tip shown when a channel won't play no longer covers the card's title.
- **Adding a sent playlist on TVs:** "Add this playlist?" now always opens with Add playlist selected, not Don't add.

## v0.4.5: Catch-Up and Language Choices (13 December 2026)

ElBee Player adds a Catch-Up page on TVs and phones, makes choosing your languages simpler, and shows tonight's sport as soon as a TV signs in.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- New: on TVs and phones, a Catch-Up page lists what channels have just shown
- New: Make It Yours has an Only button for your own language
- Improved: on a TV, This Evening shows on Home right after you sign in
- Improved: amber words and buttons are easier to read in Light
- Fixed: on a TV, Home no longer closes when a playlist lists the same film twice
- Fixed: on a phone, the Send to TV list no longer sits empty while loading

### New

- **Catch-Up on TVs:** a Catch-Up page follows the TV Guide in the side menu, with a banner for the latest programme and Play, Just Finished, and a row for each channel that keeps an archive; See All opens that channel's days, and OK plays from the start.
- **Catch-Up on phones:** the same page is in the top bar's menu, Home gains a Catch-Up card under On Now when a channel keeps an archive, and the switch at the top of Live TV now reads Live TV | Radio | Catch-Up.
- **Only your language:** in Make It Yours and Settings › Show Content In, an Only button un-ticks every language except your device's, or English if your playlist has none in your language; it is not shown when only one language is ticked.
- **Account Ended screens:** when your provider says an account has expired or been switched off, Choose a Playlist on TVs and the phone app now say so instead of a general error.

### Improved

- **Languages follow your country:** in Make It Yours, picking a country ticks its languages and your device's, as far as your playlist has them, until you change a tick yourself.
- **This Evening on TVs:** it shows on Home as soon as you sign in, All Fixtures opens at once, and focus starts on the sport row once it has cards, unless you have something to continue watching.
- **Seasons and days on TVs:** the season buttons on a film or series page and the days on Fixtures are one connected group that scrolls sideways; Fixtures days with nothing on stay dim but can still be selected.
- **Fixtures on phones:** the day picker is a connected group that scrolls sideways and opens on the chosen day.
- **Light mode on phones:** amber buttons keep their bright colour, and amber words on Add Playlist, Hello, Loading, Help, Settings, Search and other pages are darker, so they read clearly on the cream pages.
- **Loading screen on phones:** Cancel no longer sits over the version line, and the version is easier to read in Light and Dark; the status bar icons also follow Light or Dark when the device changes to night mode.
- **Channel logos:** a logo drawn on a plain white or black square now gets the tile that matches it.
- **Send to TV on phones:** the camera-link screen follows the app's Light or Dark look, and the playlist list shows a loading sign until your playlists are read.
- **Home on TVs:** a row no longer slides along when focus moves to its second card, and the sport card shows its minutes in full.

### Fixed

- **Home on TVs:** Home no longer closes when a playlist lists the same film twice; More Like This, the episode row, the Feed list and Manage Categories on TVs, and lists on phones, are protected the same way.
- **Live TV rows on TVs:** the row above the selected one no longer draws a second line.
- **Server Sign-In on phones:** Back and Sign In stay in view above the keyboard and navigation bar while the form scrolls.

## v0.4.4: A Smoother TV App (10 December 2026)

ElBee Player opens Live TV and the TV Guide faster on TVs, lets you hold to move quickly through a film, and makes Back and sending a playlist more dependable.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Improved: on a TV, Live TV and the TV Guide open and come back faster
- New: on a TV, hold Left or Right on the timeline to move quickly through a film
- Fixed: on a TV, pressing Back again and again no longer reopens full screen
- Improved: on a TV, a gentle glow moves behind Home's banner as you browse
- Improved: on a TV, Movies and Series fit more posters on screen
- Fixed: sending a playlist to your TV works while a VPN is on

### New

- **Moving through a film on TVs:** hold Left or Right on the player's timeline to glide through a film or a catch-up programme, faster the longer you hold, with the new time shown in amber; playback jumps there when you let go, and a short press still skips as before.
- **Now Playing in the TV side menu:** when it is selected it says "Hold OK to close", the remote's Menu key opens Full Screen and Close Video, and the Stop key stops what is playing.
- **Empty Favourites on TVs:** with nothing saved yet, Favourites offers Go to Live TV, Go to Movies and Go to Series.

### Improved

- **Live TV and the TV Guide on TVs:** both open faster with large playlists, and coming back from full screen shows your channels straight away.
- **Home on TVs:** a soft glow sweeps behind the banner each time you move to another title and keeps drifting gently while you stay on one; it stays still when the device's animations are turned off.
- **Movies and Series on TVs:** the page name and the category you are in share the top line, so two full rows of posters fit with a third peeking below.
- **Settings › Playlists on TVs:** the open playlist's card is more compact, and Other Playlists is one tidy list with a count.
- **Film and series pages on TVs:** moving back up to Play, Add to Favourites or the versions brings the title and description back into view.
- **Player menus on TVs:** closing Subtitles, Audio Track, Feed, More or Channels puts you back on that button.
- **When a film or episode can't play on TVs:** the message sits in the middle of the screen with room above it, and its tip talks about the film or episode rather than channels.
- **The app's icon on TVs:** it now sits on ElBee's cream tile, so a TV's launcher no longer shows it on a black square.
- **The Home banner on phones:** in landscape with a large font, the top of the banner stays clear until you scroll.
- **Skipping:** pressing skip several times in quick succession now adds up from where the last press landed.

### Fixed

- **Back on TVs:** Back from the side menu while something plays now stops it, and the next Back asks you to press Back again to exit, instead of reopening full screen.
- **Categories in Live TV and the TV Guide on TVs:** scrolling the category list no longer loads categories as you pass them, and Back or Left leaves your category, channel and time as they were.
- **Highlighted categories on TVs:** the selected category's rounded ends are no longer cut off.
- **History and Favourites on TVs:** the first card's left edge is no longer cut off when it is selected.
- **Sending a playlist to your TV:** Send to Another Device now finds and reaches the TV while a VPN is on, as long as the VPN allows local network access.

## v0.4.3: A Steadier Phone Player (9 December 2026)

ElBee Player has a steadier phone player, fixed Search, subtitle and audio names in your language, and a tidier phone app with History and reorderable playlists.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Fixed: on a phone, Search keeps your place and its keyboard key works
- Improved: on a phone, the player scrolls steadily and pages open at the top
- Improved: subtitle and audio names now appear in your language
- New: History in the TV side menu and the phone's menu
- New: reorder your playlists, and Settings › Playlists is tidier
- Fixed: Home's Sports row puts your own country's channels first

### New

- **History on TVs:** History now sits in the side menu right after Favourites, and See All on Continue Watching still opens it.
- **History on phones:** History is in the ⋮ menu in Home's top bar, with Recently Added, Radio and Favourites.
- **Reorder Playlists:** with two or more playlists, Settings › Playlists has a Reorder Playlists button; the order is kept and used wherever you choose a playlist.

### Improved

- **Playlists on TVs:** only the open playlist is a full card, and the others are compact rows with Make Active and More.
- **Playlists on phones:** only the open playlist is expanded, the others sit in one Other Playlists list, and Add Playlist is the one button below.
- **Search results on phones:** Films and Series show as a grid of three posters across, and All shows each as a row you can scroll sideways, with See All.
- **The phone player:** a slim bar with Play and Pause stays under the picture as you scroll, and the list below no longer jumps.
- **Film and episode pages on phones:** every season is shown in full, and the episode that is playing is marked.
- **Categories on phones:** Movies, Series and Live TV have one tidy row for the category and its count, with TV Guide and Favourites beside it on Live TV.
- **Playback problems on phones:** a film, episode or channel that can't play gets one clear card with Try Again and Why Isn't This Playing?, over a dimmed picture.
- **The Home banner on phones:** the foot of the picture is darker, so the title stays clear on bright artwork.
- **Live TV and the TV Guide on phones:** your first visit opens on channels and programmes without a wait.
- **Subtitle and audio names:** tracks are named in your device's language, keeping labels such as SDH and Forced, and every track a stream offers is listed.
- **Versions of a title:** copies that would share a name are told apart by year or by number, and switching between them stays on the same page.
- **Recently Added Series:** See All on that row now opens the page on Series.

### Fixed

- **Search on phones:** opening a result puts it in front of Search, Back returns to the same results with the cursor at the end, and the keyboard's Search key works.
- **Pages on phones:** the player's list, History and Search results open at the top, and tapping the tab you are on scrolls back to the top.
- **Sports row:** channels from your own country come first, including those whose names use short country codes, such as three letters.
- **Light mode on phones:** the status and navigation bar icons stay dark on the pale pages, and full-screen pages reach the screen's edges.

## v0.4.2: A Livelier Phone App (9 December 2026)

ElBee Player has livelier buttons, menus and progress bars on phones and tablets, and a more consistent, easier-to-read TV app.

Your settings and playlists are all kept: none was renamed or reset.

### In short

- Improved: on a TV, the live picture now sits at the top of every page
- Improved: on a TV, Back in the TV Guide gets you out in fewer presses
- Improved: on a TV, long channel names that end differently can be told apart
- Improved: on a phone, buttons, menus, lists and progress bars have a livelier look
- Fixed: on a phone, pages no longer jump when you change page
- Improved: a new bee and TV logo inside the app

### Improved

- **One small picture on TVs:** while you browse, the live picture sits at the top of every page and no longer covers anything.
- **TV Guide keys:** Left from now reaches the channels, Rewind goes back an hour, and Back goes to the side menu.
- **Long channel names on TVs:** the highlighted row scrolls its full name, so similar names can be told apart.
- **The same warm glow on every TV page:** pages now look alike from one to the next.
- **A new look on phones and tablets:** buttons, menus, lists, sheets, dialogs and progress bars move and change shape as you use them.
- **A tidier Playlists page on phones:** each playlist has its own card, and Remove Playlist sits apart from the rest.
- **The bee and TV logo:** the welcome screen and the rest of the app show the new drawing.

### Fixed

- **Page changes on phones:** pages no longer jump or slide in from a corner.

## v0.4.1: Easier to Get Around (8 December 2026)

ElBee Player is easier to get around on TVs, has a new-look TV player and a tidier phone player, and no longer hides titles that don't show a language.

Your settings and playlists are all kept, except that Other leaves your language choice: what shows no language is now always kept.

### In short

- Improved: on a TV, choosing a page in the side menu goes straight to it
- Improved: on a TV, your place stays put while you browse categories
- Improved: on a TV, the player has the new look, with a Favourite button
- Improved: on a phone, only the picture stays pinned, with a slim Pause bar under it
- Fixed: choosing your languages no longer hides titles that don't show a language
- Improved: Search puts your country's channels first and groups copies of a film or series

### New

- **Favourite button in the TV player:** it sits beside Channels, under the new progress bar.
- **First-time tips for changing category:** Live TV and the TV Guide show a short tip the first time you open them, and the TV Guide says that Menu changes the category.
- **Reminder bells in Later On:** Live TV's Later On list has bells, so you can be reminded of a programme.
- **Previous and Next Channel on a phone:** a live channel you can't rewind now has Previous Channel and Next Channel buttons.
- **Empty pages explain why:** Movies and Series say when your language choice has hidden everything, and where to change it.
- **One poster for copies of a title:** copies of one film or series (such as HD and 4K) show as a single poster that lets you choose a version.

### Improved

- **Straight to the page (TV):** pressing OK on a page in the side menu closes the menu and puts you on that page.
- **A new TV player:** the controls are grouped under a new progress bar, and subtitles move above the channel name while you change channel.
- **Mini-player on a TV:** it is always in the top-right corner, without writing over its picture. The TV Guide shows what's playing at the top instead, so the guide has more room.
- **Live TV on a TV:** the page shows what's playing at the top, and what's on takes the channel's colour.
- **A clearer TV app icon:** a clearer icon on TV home screens; Fire TV's app grid follows in a later update.
- **A tidier phone player:** only the picture is pinned and the rest scrolls, with a slim bar under the picture holding Play/Pause and LIVE.
- **Newer controls on a phone:** buttons, two-way toggles, lists and progress bars use the Material 3 Expressive designs.
- **Series on a tablet:** a series opened from Search, Favourites or History opens beside the Series list, in the new design.
- **Search puts your country first:** your country's channels come first in the results.
- **Where Live TV starts:** with no Default Channel Category chosen, Live TV and the TV Guide open on your country's main list.
- **No empty categories:** categories with no channels are no longer listed.

### Fixed

- **Your place is kept (TV):** browsing Movies and Series categories slowly no longer jumps away from the list, a channel stays selected while its options load, and Left from the first poster goes back to the category you're in.
- **Holding OK (TV):** holding OK to open a channel's options no longer picks one of them by itself.
- **Nothing cut or covered (TV):** category highlights, title pages, a part-watched film's buttons and the search box now fit, clear of the mini-player.
- **Asked once (phone):** playing something no longer asks about notifications every time you open the app.
- **Titles with no language shown:** anything whose name and category show no language is always kept when you choose your languages, so the "Other" choice is gone.
- **Continue Watching:** an episode keeps its description after a restart.
- **More Like This:** it no longer lists another copy of the title you're looking at.

## v0.4.0: Lamplight (7 December 2026)

ElBee Player has a new, warmer look on TVs, phones and tablets, pages for Favourites and History, and a TV Guide that opens quicker on slower devices.

### In short

- New: every page has a warm new look, with a clear amber highlight on a TV
- Improved: on a TV, Home, Live TV and the TV Guide are redesigned
- New: Favourites and History pages, and Continue Watching says how much is left
- Improved: on a phone, the player is new, with one row of controls
- New: short tips the first time you reach something, and a Reduce Motion setting
- Improved: the TV Guide opens about twice as fast on a slow TV stick

### New

- **Home says what you're on (TV):** the top of Home tells you about the card you've moved to, over a soft wash of its colour, with what's on now underneath. Sport shows as fixture cards with the number of matches. Hold OK or Menu on a card to add it to Favourites or remove it. With few channels and no guide, Home offers Go to Live TV and Go to TV Guide instead of staying blank.
- **Search by Voice (TV):** Search has a Search by Voice button.
- **Favourites page:** a page of its own, after Series in the TV's side menu, and from the menu at the top or Home's See All on a phone. It shows favourite channels with what's on, then films and series.
- **History page:** it opens from See All on Continue Watching. It lists what you watched, with the time in your device's 12- or 24-hour clock, and recently watched channels. On a phone, tap to carry on or remove an item from its menu.
- **Time left:** Continue Watching, title pages, History and the mini-player say what is left ("23 min left", "1 hr 02 left"), rounded up, never "0 min left".
- **Tips when you need them:** a short tip shows the first time you reach the TV Guide, Live TV, the mini-player or a channel that doesn't answer. The rest of the screen dims while it shows, it appears only once, and never over a playing video. Settings › General › Help › Show Tips Again brings them back.
- **Reduce Motion:** a new choice in Settings › Appearance › Motion. Automatic follows the device; On swaps slides and bounces for gentle fades.
- **A page for an ended account:** when a provider account has expired or been switched off, a full page says so, with Try Again, Edit… and Remove….

### Improved

- **Clear focus on a TV:** whatever you're on has an amber edge and lifts slightly, the same on every page, with one focused thing at a time.
- **Live TV in three columns (TV):** categories, channels, and what's on and later on in the channel's colour, side by side. Categories are grouped under country headings. The channel menu (hold OK or Menu) shows the channel's logo, number and what's on, and can add it to Favourites.
- **A new TV Guide (TV):** today and the next six days in one strip, a red marker at the current time with an unbroken now line, and the programme you're on opens in place with its details. It opens about twice as fast on a slow TV stick.
- **Radio (TV):** categories in one row with counts, stations four wide, and the station you choose plays in a corner panel.
- **Movies and Series (TV):** five posters across, and a title page with round buttons and season choices that opens out of the poster you pressed.
- **Search and Recently Added (TV):** results under clear headings; Recently Added switches between Films and Series and groups them into Today, This Week and Earlier.
- **Menus and panels (TV):** Subtitles, Audio Track, Feed and Watch On open as a panel at the side; Up Next, the PIN, playback errors and Settings take the new look.
- **A new phone player:** in portrait, the picture sits at the top with one row of controls under it, Play and Pause in the middle, then a row of labelled actions (Favourite, Channels, Subtitles, Audio, Feed, More), the channel's day, and more from the same category. Films and series also play in landscape, always dark, with large controls.
- **Live TV and Radio on a phone:** one switch at the top of Live TV moves between them, with one row of categories and their counts; the playing channel stands out in its own colour.
- **TV Guide on a phone:** joined days, a red marker at the current time, and a programme's times that are never cut short.
- **Home, Movies and Series on a phone:** a new Home card at the top, sport as a timetable of fixtures, and Search Films and Search Series at the top of their pages. Home, Movies and Series are prepared in the background, so a first visit opens straight onto the page.
- **Search on a phone:** one round search box with filters for All, Channels, Radio, Films and Series, each with a count.
- **Mini-player and sheets on a phone:** the mini-player takes the colour of what's playing, and Subtitles, Audio Track, Feed, More and the channel menu open as sheets from the bottom.
- **A new look on every page:** every page on both devices takes the new design. Warm dark surfaces (and warm light ones in the Light appearance on phones and tablets), one amber colour for Play, Save, Sign In, toggles and progress, round buttons, and cards that take a soft tone from their channel or film. A channel or film with no picture gets a warm tile with its initials instead of a grey box.
- **Smoother moves between pages:** pages slide or fade into each other, a title page grows out of its poster and shrinks back into it, and the picture grows or shrinks between the player and the mini-player instead of cutting through black.
- **Bigger numbers read easily:** counts have a thousands separator ("All Films 35,012").

### Fixed

- **Missing TV Guide programmes (TV):** a channel whose day didn't load is asked for again, so its earlier programmes and Catch-Up come back.
- **Back to a live channel on a Fire TV:** a live channel plays again on return even when the device paused it on the way out; a Pause you pressed just before leaving stays paused.
- **Back from a film:** the title page's buttons show Resume and Start Over straight away, never Play first, and a film's place is saved as soon as it starts.
- **Search shows what's on:** a channel in the results shows its programme as soon as the guide arrives or the programme changes, instead of "No programme information" until you type again.
- **Channel logos:** a logo that didn't load is asked for again after a while, and logos fade in with their tile on a slow device.

## v0.3.29: Back Where You Were (6 December 2026)
This update makes a video play again when you come back to the app, and adds a Video Decoding setting for channels that show a black or green picture.

### In short
- Leave the app with a video playing and come back: it now plays again, where you left it, instead of showing a paused or black picture.
- A live channel picks up at what's on now; a film or an episode carries on from where it was, even after a while away.
- A video you paused yourself stays paused.
- A new Video Decoding setting in Settings › Playback can help when a channel shows black or green, or freezes.

### Playing again on return
- **Back where you were:** leaving the app (Home, another app) paused the video, and nothing played it again on return, so it came back paused with no controls. On a Fire TV Stick the picture was black. It now plays again on its own, full screen or in the mini-player: a live channel at what's on now, a film or an episode where it was. After a minute away, when the stream has been closed to free the connection, it opens again in the same place. A video you paused, or one paused by the screen locking, stays paused.

### Settings
- **Video Decoding:** a new choice in Settings › Playback. Automatic, the default, uses the device's video chip as before. Software decodes on the processor instead, which can help when a channel shows a black or green picture or freezes; it may stutter on HD, and anything it can't play still uses the chip. It applies from the next channel or film you play.

## v0.3.28: Where the Slowdown Is (6 December 2026)
This update makes Check Connection say where a slow channel's trouble is, and fixes the player's heart on a channel and the sport fixtures page.

### In short
- Check Connection now measures how fast a channel arrives against what it needs, and says whether the slow part is your Wi-Fi, the way to your provider, or your provider itself.
- It shows your Wi-Fi signal and, when a VPN is on, says so, with advice for choosing a VPN server.
- It can tell when your internet provider may be blocking the server, and says what to do.
- A new Test My Internet Speed button, pressed only by you, checks your internet on its own and sets it against the channel.
- The heart in the player now adds a channel to Favourites, so it shows in Home's Favourite Channels.

### Check Connection
- **Channel speed:** after the channel step, a new Channel speed step reads the channel for up to 10 seconds through the same request (never a second stream) and says whether it keeps up, how fast it arrived against what it needs, and how long the provider took to start it.
- **Your Wi-Fi:** the Internet step shows how the device is connected and, on Wi-Fi, the signal and link speed. A weak signal or a slow link is named as the slow part. A VPN is noted, with advice when the slowdown is on the way to your provider.
- **A blocked server:** when the provider's address leads somewhere no public server is, or a web page comes back where your account or the channel should, Check Connection says your internet provider may be blocking the server.
- **Test My Internet Speed:** a button on the result. It downloads test data from a public speed-test service for up to 10 seconds, only when you press it and never while something plays, then says whether your internet or the way to your provider is the slow part.

### Small fixes
- **Favourite channels:** the heart in the player did nothing for a channel or radio station. It now adds it to Favourites, and it shows in Home's Favourite Channels.
- **Sport fixtures:** when the guide changed while the fixtures page or the sport row was reading, the page could briefly say there was nothing on. It now keeps reading until the new guide's answer is in.

## v0.3.27: Steadier (5 December 2026)
This update fixes the sport row showing a match that isn't on, keeps Home from ever being blank, leads to Recently Added from Home on a TV, and fixes a handful of small things in the player and settings.

### In short
- The sport row no longer shows an old match as on now: not when a channel's guide only repeats the match in the channel's name, not when a channel's name gives a kick-off time but no date, and not when its listing gives another day's date.
- Home is never blank: with only a few channels and no guide it says why, and takes you to Live TV or the TV Guide.
- On a TV, Home's Recently Added rows now end in See All. On a phone, More Like This now shows for films and series with no genre.
- On a TV, Back right after opening a channel leaves full screen at once, and Network Buffer's Left and Right behave at the ends.

### Small fixes
- **Back just after opening a channel on a TV:** Back in the first few seconds only hid the controls. It now leaves full screen at once, unless you brought the controls up yourself.
- **Pause from the notification on a TV:** pressing Pause on ElBee's own notification just after the picture's frame rate changed could be ignored. It now always pauses.
- **Network Buffer on a TV:** at the shortest or longest setting, Left or Right now moves on to the next thing (Left opens the menu), and two quick presses both count.
- **Sport row requests:** a guide request for a sport channel that was stopped just as it began could keep that channel from being asked again until the app restarted.
- **Home with nothing to show:** a playlist of a few channels with no guide left Home blank. It now says why, and takes you to Live TV or the TV Guide.
- **More Like This on a phone:** a film or series with no genre now shows More Like This, as it does on a TV.
- **Recently Added on a TV:** Home's Recently Added Films and Series rows now end in See All, which opens the whole Recently Added page.
- **Sport row, matches that aren't on:** a channel whose guide just repeats the match in its own name no longer shows that match as on now every day. A channel whose name gives a match with no time, or a kick-off time but no date, only joins a card that another channel's guide, or a name dated today, confirms. A match whose listing or channel name gives another day's date is left out.

## v0.3.26: Back to What Plays (5 December 2026)
This update adds Check Connection for when channels won't play, takes you back to what's playing in one press on a TV, makes signing in and editing a playlist simpler, adds Network Buffer and Stream Format for unsteady connections, switches your TV to the right frame rate and keeps playing, and brings first-run tips, an Up Later row and a kick-off countdown to Home.

### In short
- If channels won't play, Check Connection in Settings › Playlists shows step by step whether your device, your provider's addresses and your sign-in are working, and what to do about the first thing that fails.
- On a TV, the side menu starts with what's playing, and one press of OK takes it back to full screen.
- Signing in is easier: details pasted from an email are cleaned up, and a refused sign-in says why. On a TV, Edit Playlist shows just the basics, with the rest under More Options.
- Two new settings, Network Buffer and Stream Format, help when channels are slow to start or stutter. With Match Frame Rate on, the TV switches to the right rate for each channel and the channel keeps playing.
- Home has a new Up Later row for your favourite channels, sport cards count down to kick-off, and each channel shows once.
- If your guide looks a whole hour out, Live TV and the TV Guide offer to set Guide Time Offset; it is never changed without you.

### Back to what plays
- **Now Playing in the menu (TV):** while something plays, the side menu starts with Now Playing, named after the channel or title, and one press of OK opens it full screen. A short line under the small picture, on a solid backing so it reads over the page, says so for a few seconds each time it appears or you come back to Home. A one-time tip explains it the first time, and the line follows once the tip closes. Play/Pause and Pause on the remote still pause, with the menu open too; with the menu open, Play takes you to what's playing.
- **Open player (phone):** the Now Playing bar ends in an open arrow, and TalkBack says "Open player". A tap opens the player from Home, TV Guide, Search and Settings.

### Signing in
- **Pasting your details works:** spaces, line breaks and invisible characters that come with a username, password or address copied from an email or a message are removed before signing in, on Add, Edit and a playlist sent from your phone, and from a pasted TV guide link. Spaces inside a password are kept.
- **A refused sign-in says why:** "The username or password wasn't accepted" now shows only when your provider says so. When your provider refuses the connection, sends a web page or sends nothing, the message says that, with your provider's own words when it gives some. For a saved playlist it points to Check Connection; while you're adding one, it asks you to check the address and try again. An account that has ended, is turned off or has every connection in use says so.

### A calmer Edit Playlist (TV)
- **Edit Playlist shows only the basics:** the address, username and password (with Show) and the playlist's name, then Save as the one amber button with More Options beside it. Back is the only way to cancel, and nothing scrolls.
- **More Options:** one page of rows, each with a line and its current value: Backup Addresses, Use Another Guide, Paste a Full Link, Use an M3U Link Instead, Stream Format and Clear Channel Matches. Back keeps what you typed.
- **Add Playlist's server form looks the same:** the basics, Sign In and More Options.

### Stream Format
- **Stream Format (Server Sign-In):** Edit Playlist has a new Stream Format row: Automatic (recommended, as before), HLS (.m3u8) or MPEG-TS (.ts). If channels are slow to start or stutter, try the other format; the other one is still tried if your choice doesn't play. It applies to the main and backup addresses from the next channel you open, and each playlist keeps its own. M3U playlists don't show it.

### Check Connection
- **Check Connection:** a test that shows, with a tick or a cross for each step, whether your device is online, your provider's main and backup addresses answer, your sign-in works (account status, expiry, connections in use) and, for one channel, what your provider answers, with one line saying what to do about the first thing that fails. Start it from Settings › Playlists, or from "Why Isn’t This Playing?" when a channel doesn't play. Copy Result gives text with no password, username or full address (on TV it shows the text too). It checks all your provider's addresses at once, contacts only those addresses, never opens a second stream while something is playing, and stops straight away when you press Back.

### Playback
- **Network Buffer:** Settings › Playback › Player has a new Network Buffer, from 1.0 to 5.0 seconds in half-second steps (1.5 s as before). More is steadier on a slow connection but starts later. On a TV, Left and Right change it. It applies from the next channel you open; what is playing is not interrupted. A live channel may start sooner than the chosen buffer.
- **A channel that won't play no longer shows the last one:** when a channel fails before it starts, its message now shows over a black picture instead of the previous channel's last frame.
- **Smoother switching to the stream's frame rate (TV):** with Match Frame Rate on, the TV now waits until a channel has played for a few seconds before switching, so flicking through channels no longer blanks the screen. A new choice under it, When to Switch, can limit it to switches the TV makes without going black (Android 11 and later).
- **The right frame rate for channels that don't state theirs (TV):** the rate is now read from the last two seconds of the picture itself and taken only when it is a standard one (24, 25, 30, 50 or 60 and their TV twins), so moving the picture to full screen, leaving the app or changing channel no longer leads to a wrong mode such as 48 Hz for a 50 frames-a-second channel.
- **Keeps playing when the TV switches frame rate:** on some TVs the switch briefly cut the sound link, and the channel paused as if headphones had been pulled out, or because the device itself sent a pause. It now plays straight on.
- **Channel names stay readable (TV):** on a focused Live TV row with several feeds, the name no longer shrinks to a letter; the "Hold OK to choose a feed" tip gives way first, then the number of feeds.

### Behind the scenes
- **Why the app closed:** when the app closes by itself (a crash, not responding, or the device running short of memory), it now keeps a note of why on your device. Check Connection's Copy Result adds one line about it, so you can pass it on when asking for help. A crash or "not responding" from the last week is shown before a later routine close by the device. Nothing is sent anywhere.

### Rating
- **Rate ElBee Player (Google Play build only):** after a few days and a handful of launches, the Google Play build may ask Google Play to show its rating card when you reach Home: never while something plays, not within a minute after it stops, not on the first launch after an update, and at most once in 90 days. Settings › Help and Tips › Rate ElBee Player opens the app's page in Google Play. The build from our website never asks and has no such row.

### Guide Time Offset
- **An offer when the guide is an hour out:** when matches are listed a whole hour away from the kick-off times their titles write, on every country that has such proof, Live TV and the TV Guide show a one-line offer ("This guide looks an hour late: matches listed at 9 PM kick off at 8 PM. Set Guide Time Offset to −1 hour for all playlists?") with Set and Not Now. It is never applied for you, a half hour is never offered, and Not Now is remembered for that playlist. Set moves Live TV, the TV Guide, Now Playing and reminders together.
- **A set offset shows:** "Guide −1 h" (or +N) appears beside the Live TV and TV Guide titles on TV, and under them on a phone, while Guide Time Offset isn't 0.

### Sport row and Home
- **One card per channel:** On Now and the sport row show a channel once, whichever of its versions (4K, HD, SD) the provider lists; "also on N" counts the other channels, and each one's versions are under Watch On.
- **"Starts in N min":** a sport card for a match starting within 30 minutes says so, counting down each minute.
- **Up Later:** a new Home row with what's coming on your Favourite Channels in the next three hours, nothing already on. It is hidden when there is nothing, and switched on, moved or off in Settings › Appearance › Home Screen.
- **Remind Me notification (phone):** a reminder now also arrives as a notification a minute before the programme ("Starting soon on" the channel), with a Watch button that opens the channel. Reopening the app later doesn't open that channel again. The first time you set a reminder, Android 13 and later asks if the app may send notifications; if you say no, the reminder card inside the app is all you get, as on a TV.

### A cleaner look
- **No capitals on buttons (TV):** the main button of a step (Sign In, Get Started, Start, Next, Got It, Try Again, New Code, They Match, Add Playlist) is written in title case like every other button, instead of capitals.

### Small fixes
- **Player controls no longer overlap (phone):** in portrait the buttons along the top of the picture could run under the collapse arrow on a narrow phone, with the quality label showing through. They now share one row and fit at any phone width; the quality, which picks the feed, sits beside the channel number under the picture. Where there's no guide, the line under the programme says "Rewind the last hour" instead of "Catch-Up".
- **Channels start first time on a one-connection provider:** when you open a channel, the app's own background requests already under way (badges and the sport row's guides) are stopped first, so a provider that allows one connection doesn't refuse the channel. They're asked again once it closes.
- **Search shows more channels:** the channel results hold up to 40 channels, counting a channel with several feeds once; before, a search that matched many feeds of a few channels showed fewer cards than it could.
- **Search after a title page (TV):** results typed while your library was still loading are searched again when it finishes, even if you opened a film or series from them in the meantime.
- **Sport row, other countries' tags:** a sports channel tagged for another country in your own list is no longer taken for your country's copy of the same channel.
- **TV Guide now line:** the red dot and line stop at the channel column's edge instead of reaching a few pixels over it.

### First run and Back
- **First-run tips:** the first time Home shows, a few short cards point out the side rail (the bottom bar on a phone), the TV Guide, the sport row and how to open options (hold OK on a TV, long-press on a phone). Skip or Next; Back skips. They show once and never over playback. Settings › Help and Tips (About on a phone) shows them again and gives the support address, elbeehq.com/support.
- **Press Back again to exit:** on Home, the first Back says "Press Back again to exit" for two seconds; a second Back within them leaves the app. On a TV the rail still opens first, and Back from other pages still goes back one level.

## v0.3.25: All Together (4 December 2026)
This update stops Home freezing on large playlists, makes the sport row quicker and better at finding your own country's channels, puts live times right, lets you scroll What's New on a TV and shows 0.3.24's notes again, draws the TV Guide's now line over the programmes, lets you choose a backup channel, and gives the app a cleaner look.

### In short
- Home no longer freezes on large playlists, and the sport row shows its cards sooner, starting with your own country's sports channels.
- Live TV, the player and the TV Guide show the right times for what's on, whatever your provider's clock, and follow your device when its time zone or clock changes.
- On a TV, What's New and the update prompt scroll with Up and Down. If you last saw 0.3.24, its notes show again below this update's, on a phone, tablet or TV.
- You can choose a backup channel for any channel in Live TV, played if the channel stops while you watch and none of its feeds or backup addresses come through.
- Search shows a channel once with its feeds, and the TV Guide's red line for now runs over the programmes.
- A cleaner look: one clear system font, one set of rounder icons, one style of button, bigger channel logos and a calmer amber Play button.

### Home and the sport row
- **Home stays smooth on large playlists:** the sport row picks its events away from the screen's own work, so scrolling Home while it loads no longer freezes it.
- **A quicker start:** at launch the logo shows sooner, and Home follows in its own moment instead of the screen staying blank while it's laid out; opening your playlist no longer waits for that first picture.
- **Your country's sports channels first:** the sport row leads with your own country's sports channels, however your provider labels its sports categories, and a match plays on your country's own copy of a channel.
- **Sport cards sooner:** the sport row reads far less of the guide and does much less work, so its cards appear within seconds on large playlists, and a relaunch keeps showing the last row while it refreshes (from the second launch after this update, and not after you change Preferred Country). Sports lists whose names end with two country codes, or with a two-letter word that is also a country code, are no longer taken for one country and dropped.

### Live TV and times
- **Times that are right:** a guide that gives only local times is read with your provider's clock as learnt from its own answers, as catch-up is, so what's on now and next, the player, Now Playing and the TV Guide agree.
- **Your clock, your zone:** changing the device's time zone or clock redraws the times in lists and rows at once, the TV Guide's now line follows within half a minute and its half-hour marks when you next open it; the small corrections of network time are ignored; the phone TV Guide moves on at midnight; in a zone a part-hour from UTC the TV Guide's half-hour marks fall on your own hours and half hours.
- **Reminders keep up:** changing Guide Time Offset moves your reminders with their programmes, so the guide still shows them as set and OK still cancels them.
- **A backup channel you choose:** in Live TV, hold OK or Menu on a TV, or long-press on a phone, then Choose Backup Channel… to pick another channel from your playlist or give a link. If a channel you're watching stops, or starts answering "not found" or "forbidden", and none of its feeds or your provider's backup addresses come through, it switches to your backup once and says "Switched to backup channel". A channel that doesn't open at all shows the usual message instead. The list never offers the channel itself, and the menu says when a backup is no longer in your playlist. The channel's name and guide stay on screen. A backup in a locked category is skipped while the lock is on. Backup channels are kept per playlist on this device; Reset Category Choices clears them.
- **Fewer requests while you watch:** while a channel plays, full screen or in the mini-player, format badges and the sport row's guide updates wait until it stops, even those already queued when you pressed play, so far fewer requests go to your provider beside the stream.
- **Feeds in the row's menu:** on a TV, holding OK on any Live TV row opens its menu, with Watch On first for a channel with several feeds.

### Search
- **One card per channel:** a channel that comes in several feeds is one result with "2 feeds", as in Live TV.
- **Searches catch up:** a search typed while your playlist loads runs again when it's ready, instead of staying on No Results.

### TV Guide and What's New
- **The now line over the programmes:** the TV Guide's red line for the time now is one unbroken line from the dot on the ruler to the last channel, drawn over the programmes and their titles.
- **Notes that scroll on TV:** the update prompt's What's New and the What's New shown after an update move with Up and Down whichever button has focus; "Up and Down scroll." shows under notes longer than the box.
- **0.3.24 again:** if you last saw 0.3.24, What's New shows its notes again below this update's, on a phone, tablet or TV, because they couldn't be scrolled on a TV.
- **A clean start is a clean start:** clearing the app's data now behaves as a new install, with no What's New.

### A cleaner look
- **One font:** every title, number and time is set in your device's own font, with weight and spacing doing the work the old display face did. Titles in Greek, Cyrillic and other scripts no longer change font halfway through, and times and channel numbers line up.
- **One set of icons:** rounder, lighter icons in five sizes, outlined at rest and filled when something is on: a favourite, a reminder, subtitles, and on a TV the page you're on in the side menu.
- **One style of button:** the same height, corners and weight of words on every button, with the icon the same distance from its words.
- **A calmer Play:** on a TV, Play is a softer amber until it has focus, then full amber with a light edge, so a focused button beside it stands out. The player's Play/Pause follows the same rule.
- **Bigger channel logos:** Live TV's and the TV Guide's logos are larger on a TV, and the phone TV Guide's are too.
- **Even spacing:** spacing on every page follows one grid.
- **Light Home's title:** "Home" over the banner picture is light, so it reads in Light as in Dark.

### Setup
- **Straight to your details:** Hello's Get Started leads to "How did your provider send your details?", the same first step as Add Playlist.

## v0.3.24: Keep Watching (4 December 2026)
This update keeps you watching when a channel stops at your provider's end, tells you in plain words what's happening, makes adding a playlist simpler and asks for your provider's backup addresses, lets you follow teams in the sport row and choose between a channel's feeds, starts films in your language, and puts catch-up times right.

### In short
- When a live channel stops at your provider's end, ElBee Player notices within about ten seconds and moves to another feed or one of your backup addresses, keeping the last picture on screen instead of going black, and says what it's doing.
- Adding a playlist is simpler: choose how your provider sent your details, fill in one short form, and add their backup addresses, which keep channels playing if one address stops working.
- Follow a team or a competition from a sport card's options, or in Settings › Live TV, and its matches come first in the sport row on Home.
- A channel that comes in several feeds (HD, 4K, a backup) lets you pick one from the player or the Live TV list, and films and episodes start in your language.
- On a TV, OK now shows the player's controls first and a second OK pauses; Up Next is a small card in the corner, and live channels no longer pause for a moment when an address is slow.
- Catch-up plays the programme you picked whatever your provider's clock. If you had set Guide Time Offset to make catch-up line up, set it back to None.

### When a channel stops
- **Noticed within seconds:** a live channel that has stopped is noticed after about 8 to 12 seconds with nothing arriving. Short hiccups never do. One reconnect, then it moves on.
- **Another feed, then your backup addresses:** a channel that doesn't come back moves to its next feed (the best first, backups last), then to your playlist's backup addresses, once round. When it plays again, a note says "Back on." and where it's playing from, the Feed button shows the feed playing so you can go back, and the next time you open the channel it starts on your usual feed.
- **The picture stays:** during a move the last picture stays on screen, dimmed, until the next one arrives, then fades across. The sound fades out rather than cutting off.
- **In plain words:** after a few seconds of waiting, the player says what it's doing: reconnecting, trying another feed from your provider, or trying your provider's backup address (1 of 2). Short hiccups stay silent, and Back and channel up and down still work meanwhile. Catch-up and films use the same words and carry on from where they were. TalkBack reads each line once.
- **When nothing answers:** if no feed or address answers, the player says the channel isn't coming through from your provider right now, with Try Again and Other Channels (Back, for a film or an episode). With no backup addresses it suggests adding them, with a button that opens Edit Playlist.
- **What just stopped goes last:** an address or feed that has just stopped is tried last on the next channels you open, for ten minutes.
- **Backups ready in advance:** once a playlist opens, its backup addresses are looked up in advance, so a move to one starts sooner. Nothing is played or signed in to.
- **M3U backups while you watch:** with a backup link on an M3U playlist, a channel from the playlist's own address moves to the backup if it stops answering, before or during playback, as a Server Sign-In playlist's does.

### Backup addresses
- **Asked for on Add and Edit Playlist:** a section headed "Backup addresses (recommended)" says what they're for, with one empty field and Add Another (five at most). It's optional: Sign In never waits on it. M3U playlists say "backup links".
- **A reminder after first sign-in:** a playlist signed in with no backup addresses asks once, "Did your provider give you any backup addresses?", with Add Them and Not Now. After Not Now it doesn't ask again for that playlist.
- **On the playlist card:** in Settings › Playlists, a playlist with none says "No backup addresses", with Add.

### Adding a playlist
- **A clearer Add Playlist:** it starts by asking how your provider sent your details: "A username, password and address" or "One long link", with sending them from your phone or computer and trying the demo set apart below. Each then has one short form in order (address, username, password, backup addresses, a name), and a long link pasted with “Paste it here” under the address fills in the rest. When something's not right it says so in plain words. TV and phone.

### Sport
- **Teams and competitions you follow:** hold OK (TV) or long-press (phone) on a sport card or a fixture to follow either team or the competition, or type them in Settings › Live TV › Followed Teams and Competitions. Their matches come first in the sport row, and their cards say Followed. What you follow stays on this device.
- **More of your sports channels:** the sport row reads every sports category of your country, your favourite channels whatever their category, and a sports channel with no guide link finds its guide by its name.
- **A guide's wrong clock:** when a country's sports listings are clearly an hour or half an hour out, the sport row and the fixtures page move them back into place. The TV Guide itself is never changed.
- **There at once:** the sport row is part of Home from the first moment, showing what it last showed (games that have ended left out) while it checks for anything new, instead of appearing a moment later and moving the page down. The fixtures page likewise opens on its last list.
- **Lighter on your provider:** sports guides are asked for one channel at a time and kept between visits, and the bigger guide downloads wait for a moment when nothing is playing and the connection isn't metered.

### Player
- **OK shows the controls first (TV):** with the controls hidden, OK only brings them up, on Play/Pause, so a second OK pauses. Holding OK no longer pauses either. While Up Next shows, OK still plays the next episode, and on a live channel holding OK still opens the channel list. Left and right still skip. This works the same for live channels, films, episodes and catch-up.
- **Play/Pause pauses at once (TV):** the remote's Play/Pause button pauses or plays straight away even when the controls are hidden. Before, the first press only brought the controls up.
- **Choose a feed:** on a channel that comes in several feeds, a Feed button beside Subtitles and Audio shows the one playing ("HD") and lists them all, backups marked; choosing one switches at once. In Live TV, hold OK (TV) or long-press (phone) on a row that says "2 feeds" for the same list; a hint says so the first time. Your choice is remembered for that channel on this device (Reset Category Choices clears it).
- **A smaller Up Next:** the card is now one line in the bottom-right corner ("Up Next · S1 E2", a countdown, Play Now and a close), about a quarter of its old size, so the credits stay visible. On a TV, Play Now has the focus and Back closes the card without leaving the player. Closing it in the last minute stops the next episode starting by itself.
- **No more short pauses on live channels:** when your provider was slow to send part of a channel, the player sometimes restarted it while the picture still had plenty to play, a brief freeze about once a minute. It now restarts only when the picture has really stopped, and a small jump in a channel's sound timing no longer restarts it either. After a wait it gathers a little more before playing on.
- **Audio in your language:** with Audio Language left at Stream Default, a film, episode or channel with several audio tracks starts with the track in your preferred country's language, then in one of the languages you show content in, and only otherwise with its own choice. An Audio Language you've chosen still comes first.

### Catch-Up and guide times
- **Catch-Up by your provider's own clock:** catch-up now works out your provider's clock from the guide itself, for each of your playlist's addresses, and follows its summer and winter time. Before, catch-up could play the programme an hour or more either side of the one you picked. Until the clock is known, catch-up waits rather than guessing.
- **Programme times from their exact moment:** where the provider gives a programme's exact start and end, those are used, so a guide written in another time zone no longer shows times out by an hour.
- **More guide files read right:** a downloaded guide's times are now read however their time zone is written, and a time zone that can't be right leaves that programme out instead of moving it.
- **Kick-off times in sport titles:** a time given with a standard time-zone name is read as that zone all year; a place's time follows its summer time. Abbreviations that mean different places are used only where your country settles which.
- **Guide Time Offset:** if you had set it only to make catch-up play the right programme, set it back to None, or programmes will be out by that many hours.

### Live TV
- **"+1" feeds show their own times:** on a channel that comes with a "+1" (or "+2") feed, picking that feed shows the main channel's listings an hour (or two) later, unless the "+1" has a guide of its own. Catch-Up and rewinding on it use the "+1" channel's own archive, and its Catch-Up mark goes by that archive too. A "+1" feed never plays unless you choose it.
- **The guide of the feed you watch:** when a channel's feeds have different guides, the row, the player and Now Playing show the guide of the feed that plays.
- **Countries kept apart:** channels with the same name from different countries (a country prefix in front) are always separate rows, also in All Channels and combined categories.
- **Feeds from every category:** in All Channels and combined categories, a channel's feeds are found in every category it is listed in (locked ones aside), so choosing a feed and "+1" times work there too, and the row counts each feed once.

### TV Guide
- **Back to the guide at once (TV):** pressing Back from the full-screen player now shows the TV Guide straight away, on the programme you were watching, rather than reading every channel's listings again first. On Recently Watched, the channel you just watched is first.
- **Up and down keep your place in time:** until you move sideways, moving up or down lands on each channel's programme on now, even one that started before the left edge of the screen. After you move to a later or earlier programme, each channel lands on whatever covers that time, or the closest programme in a gap. Once the programme on now has ended, up and down go on from now again.

## v0.3.23: Updates That Finish (1 December 2026)
This update makes updating from Google Play finish in one go, and keeps live games in the sport row on Home.

### In short
- If you have ElBee Player from Google Play, choosing Update now shows the download, installs it and opens the app again on the new version.
- If you leave an update half way, it carries on the next time you come back to the app.
- Where Google Play can only download in the background, the app says "Downloading update…" and then "Update ready" with a Restart button, and never interrupts something you're watching.
- The sport row on Home puts your country's games first, games on now before later ones, and keeps a match you watched on another channel.

### Updates
- **Updates from Google Play finish:** Update on Google Play's update screen downloads, installs and reopens the app on the new version, instead of downloading quietly and installing only the next time the app was opened. Close Google Play's update screen and it isn't offered again until the app is next opened.
- **Update ready:** where only a background download is possible, a message shows while it downloads, then Update ready with Restart and Not Now (a snackbar on a phone, a card on a TV). It waits while something plays. The version from the releases page keeps its own updater, unchanged.
- **Your last channel waits:** with Resume Last Channel on, the channel starts only once Google Play has checked for an update, and never behind Google Play's update screen.

### Home
- **A match you watched keeps its place:** a match on several channels is ranked by the best of them, so watching it on a later channel no longer drops it from the sport row.
- **Your country first, then live games:** your country's games come first in the sport row. Within your country's games, and within other countries' games, those on now come before those still to come.

## v0.3.22: Home at Once (30 November 2026)
This update shows Home as soon as the app opens, scrolls it more smoothly on a TV, keeps your category locks in step with your provider, and makes backup addresses more dependable.

### In short
- Home appears straight away when the app opens: on a Fire TV Stick about five seconds sooner than before, on a phone in well under half a second.
- Locked categories stay locked when your provider renames or renumbers them, and Settings tells you if a lock no longer matches a category.
- A combined category's channel count no longer counts the same channel twice.
- Home scrolls more smoothly on a Fire TV Stick, and the app does much less work in the background while you browse.
- The sport row shows as soon as Home opens, instead of up to a minute later on a large playlist, and puts your own country's sports channels first.
- Playlists with backup addresses play more reliably when a server answers with an error.

### Home
- **Home at once:** when the app opens on Home, the Home you last saw for that playlist shows straight away, while your account is checked in the background. On Now and the sport row join it once the check has passed. If the check fails (the account has expired, been turned off or can't be reached), the playlist list shows the reason as before, and the saved Home is removed. A playlist whose expiry date has passed never shows it.
- **Until the check is done:** playing something or opening a title waits for it, and other pages say "Loading your library…".
- **Smoother scrolling (TV):** the cards of the row you're moving to are made ahead, and the sport row is worked out only when the guide or the names in it change, not every 30 seconds.
- **The sport row at once:** the matches the sport row last showed come back with Home when the app opens, while they're still on, until the channels' listings arrive. Each programme title is read once when the row is worked out.
- **Faster start:** the app ships with a start-up profile, so its first screens are ready sooner after an install or update.
- **Your country's channels first:** feeds made for viewers in another country, which a provider sometimes files under yours, now come after your country's own sports channels, and a match on both plays on your country's channel, with the other under Watch On.
- **Clock-change days:** on the days the clocks go forward or back, the sport row's day ends at that day's own midnight, not an hour either side.
- **Header on phones:** after a refresh that leaves Home without a banner, the header's shading no longer jumps.

### Parental Controls
- **Locks follow their categories:** each lock remembers its category's name, so when the provider changes a category's number, the lock moves to the category of the same name. A lock never loosens: if no single category matches, it stays, and Locked Categories says "Check your locked categories: some no longer match a category."

### Live TV
- **Counts in combined categories:** with Combine Duplicate Categories and Combine Channel Versions both on, a channel with versions in two of a category's parts is counted once.

### Backup addresses
- **A server error tries the other format first:** when a server answers a stream with an error before it has played, the same server's other stream format is tried before moving to a backup.
- **A removed backup:** if the address that answered is no longer one of the playlist's, the session goes back to the main address, and editing a playlist's backups signs in again.
- **Following a quiet refresh:** when a background refresh signs in at another of the playlist's addresses, the session and the "Answered by" line follow it at once.
- **Saved form state (phone):** backup addresses that carry a login are no longer kept in the form's saved state.

## v0.3.21: Sharper on the Big Screen (29 November 2026)
This update tidies the TV's Home, Settings and Live TV, makes choosing your languages quick, and adds voice search.

### In short
- The sport row on Home shows real live fixtures only, as "Team v Team" with the competition and the kick-off, one card per fixture however many channels carry it.
- The TV's side menu has seven entries: Search, Home, Live TV, TV Guide, Movies, Series and Settings.
- The app looks for a new version each time it starts.
- Settings on the TV now shows the whole list down to the foot of the screen.
- Choosing your languages is quicker: picking one language from All Languages chooses just that one, and the change shows straight away, usually with no new download.
- On Live TV you can move along the category words to reach every category, and channel numbers start at 1.
- You can search by voice: a mic button on Google TV and phones, and the remote's mic button on Fire TV.
- Scanning a TV's code with a phone that doesn't have ElBee Player opens a page that says what to do.

### Sport on Home
- **Fixtures, not programmes:** a card is a match ("Team v Team") or a named live session (a race, qualifying, a golf round, a day of a cricket match, a fight card). Highlights, repeats, classics, previews, magazines, news, studio shows and titles that only say Live are left out.
- **One card per fixture:** the same match on several channels or feeds (HD, 4K, backups) is one card on the best feed, saying how many other channels carry it. Women's and men's matches stay apart.
- **The competition beside the sport** when the guide names it, and the kick-off in your local time; a fixture whose guide time disagrees with the kick-off its title gives with a time zone isn't shown.
- **Rugby league and rugby union** are told apart, and American football is never Football.
- **Your country first:** your own country's channels lead, then what's on now and what starts soonest.
- **Today, not This Afternoon:** the row's heading never names a part of the day still to come; early in the day it says Today.
- **One channel never fills the row**, and categories of repeats aren't read for it.
- **First focus on top:** with no banner, Home opens on the sport row's first card (TV).
- **Google Play invitation:** the invitation to test on Google Play no longer shows on devices without Google Play, such as Fire TV.
- **The week's fixtures:** See All on the sport row opens every fixture from today and the next seven days, by day, sport and competition; what's on plays and what's to come offers Remind Me.
- **Watch On:** hold OK on a sport card or fixture (TV; the Menu key too), or press and hold it (phone), to choose which of the channels showing it to watch.

### TV
- **Seven entries in the side menu:** Search, Home, Live TV, TV Guide, Movies, Series and Settings, larger and easier to read. Recently Added is on Home; Radio opens from the Radio word along the top of Live TV. The playlist and what's playing are in the header; to go back to what's playing, press Play/Pause with the menu open, or Back on Home's menu while something plays.
- **Settings shows every row:** while something plays, the mini-player's picture steps aside on Settings, so the list runs the full height of the screen; what plays carries on and Now Playing stays in the header.
- **Every category along the top of Live TV:** moving right along the category words reaches every category, not only the first few.
- **One category panel:** Live TV and the TV Guide choose categories from the same panel beside the menu: it opens on the category you're in, All Channels stays at the top, the page behind follows as you rest on a category, OK picks it, and Left or Back closes it. On Movies and Series the grid follows the category you rest on in the same way.
- **Easier to read from the sofa:** the smallest words on the TV, such as times, Next lines and counts, are a little larger.
- **Home sooner:** after a start, Home appears about two seconds sooner on a Fire TV Stick.
- **The TV Guide's red line shows all the way:** the line marking now runs over the programmes instead of behind them, breaking only around the title of what's on.
- **Channel numbers from 1:** a category whose numbers ran 2, 3, 4 … now shows 1, 2, 3 ….
- **Calmer start screens:** the start and loading screens are a flat dark background with the app's icon; the status line is in the normal font, with the bar under it, and the footer lines up.
- **Search by Voice:** on Google TV a mic button beside Search's field fills it with what you say; on Fire TV, Search reminds you once to hold the remote's mic button.

### Send to TV
- **A web address in the TV's code:** the QR code on Send from ElBee Player on your phone or Mac is now an address on the ElBee site. With the app, it opens straight in ElBee Player; without it, a page says what to do. Phones and TVs from before this version still understand each other.
- **Listening the whole time:** while Add Your Playlist is open on the TV, it listens for a phone or Mac sending a playlist, whichever way in you're looking at.

### Updates
- **A check at every start:** the app also looks for a new version each time it opens, at most once an hour, as well as once a day while it stays open.
- **Google Play:** on the Google Play version, a new version downloads in the background and installs the next time you open the app.
- **What's New:** the first time the app opens after an update, it shows what changed, with every version you skipped since you last opened it; it's also in Settings › General › About.

### Languages
- **Only this one:** in Show Content In, choosing a language while All Languages is on chooses just that language (with Other, for anything without a language tag); the dialog says so, and Done and All Languages stay in view at the top.
- **Applies at once:** every choice is saved as you make it and the setting shows it straight away. Narrowing your languages applies from what is already downloaded; only adding languages downloads the playlist again.

### Phone
- **Page tops that match:** on Movies and Series the page's colour runs up behind the top bar with no edge, Live TV and the TV Guide have a gentle wash to match, and the line under the bar that repeated the playlist is gone.
- **Search by Voice:** Search has a mic button where the phone can recognise speech.
- **The week's fixtures and Watch On:** the same as on the TV.
- **Languages:** the same Show Content In rules as on the TV.

## v0.3.20.2: Receive on Your Phone (27 November 2026)
This update lets your phone receive a playlist sent from another device.

### In short
- Your phone can now receive a playlist sent from ElBee Player on a Mac, phone or TV: in Add Playlist, choose Receive from another device.

### New
- **Receive from another device:** Add Playlist on the phone has a Receive from another device button; the phone waits on your Wi-Fi with its name showing, asks you to check the code, then asks before adding the playlist.

## v0.3.20.1: Movies Back in the Menu (27 November 2026)
This update fixes Movies going missing from the menu after a playlist refresh.

### In short
- Movies (and Series) no longer disappear from the TV's menu after your playlist refreshes or you switch playlists; until now it took a restart to bring them back.
- If your language settings hide every film or series category, the page now stays in the menu and tells you how to change them.

### Fixes
- **Movies stays in the menu:** the menu checks again which pages have something in them whenever a playlist opens or a refresh finishes, not only when Home is redrawn.
- **A page that says why it's empty:** Movies and Series stay when the provider has categories for them but a filter hides them all, with a line pointing to Settings › Playlists.

## v0.3.20: The Biggest Games, and Your Playlist by the Clock (27 November 2026)
This update puts the biggest games in Home's sport row, shows which playlist you're watching beside the TV's clock, and makes sending a playlist from your phone sturdier.

### In short
- On a TV, the name of the playlist you're watching now sits beside the clock at the top right of every page.
- Home's sport row picks the biggest games when there are more than it can show: your national sides first, then your country's main sports, then finals, semi-finals and derbies.
- If your server drops the connection while your playlist is loading, ElBee Player now moves on to your backup addresses.

### New
- **Your playlist beside the clock (TV):** every page shows the signed-in playlist's name, with an amber playlist icon, just before the date and time. A long name is cut short, and shorter still when Now Playing and a library update are showing, so the clock is always whole. TalkBack reads "Playlist: Living Room".
- **Notices (direct download):** ElBee Player can show a short notice on Home, such as an invitation to a test, from a signed file on the ElBee site. On a phone it is a strip with a link and a close button; on a TV, a row that opens the link as a QR code. A notice closed stays closed. A file whose signature doesn't check is ignored.

### Changed
- **The biggest games make the sport row:** with more games than the row holds, it keeps those most likely to be the big ones: your country's national sides first, in any sport, then your country's main sports, then a final, semi-final or derby in your country's languages, then the provider's main sports channels and the teams you watch. What's on now comes first, biggest first; what's still to come is in order of start time. No competition or team names are built into the app.
- **Languages by name:** Show Content In and Make It Yours name a language by itself, "English", and add the provider's tags only when they name two or more countries, "English (UK, US…)". A provider tagging French as both FR and FRA, or Britain as both UK and GB, sees one language.

### Fixed
- **A dropped connection moves on to a backup:** a main server that takes the connection and then drops it part-way through loading now counts as not responding, so your backup addresses are tried.
- **Sending from your phone survives being stopped:** if Android closes ElBee Player while you're away copying a password, the new details you were sending, and whether to save them on the phone, come back. The password, and any address that carries one, is typed again.
- **French-Canadian and Latin channels in the right language:** a category tagged for Canada whose name says it's Québécois, or that ends in FR, is now French only, not English too; a channel whose name says LATIN, or a category that says LATIN or UKRAINE under another country's tag, counts as Spanish or Ukrainian.
- **Semi-finals in Portuguese** count as big games, a team called Derby no longer makes a match a derby, and a race's Final Practice or Final Qualifying is no final.

## v0.3.19: Backup Addresses That Take Over (26 November 2026)
This update lets you give a playlist backup addresses, and ElBee Player moves to the next one by itself when your provider's server stops responding, even in the middle of a programme.

### In short
- Add and Edit Playlist have a Backup Addresses section: other addresses your provider gives for the same service or playlist.
- When the main address doesn't respond, signing in and loading try each backup in turn, giving each address at least 12 seconds and taking up to 75 seconds in all, and the playlist says which one answered.
- With a Server Sign-In, if the server stops responding while you watch, the picture moves to the next address and a short note says "Switched to backup 1". For an M3U playlist, backups cover loading the playlist, not its guide link or switching a stream that is playing.
- Backup addresses travel with a playlist when you send it to another device.
- Adding a playlist is clearer: enter your server details first, with clear Sign In and backup address buttons, or send it from ElBee Player on your phone, even details that aren't saved there yet.

### New
- **Backup Addresses:** "Add a backup address" sits right under the server address, on phone and TV. Add a backup, move it up the order or remove it, up to five. An address that can't be used, or one that is already the main address or another backup, says so and holds Save back. A Server Sign-In backup is kept as the server alone (its scheme, host and port). For a Server Sign-In they are other addresses of the same service; for an M3U playlist, other addresses of the same playlist.
- **Answered by backup:** signing in, refreshing and loading an M3U playlist try the main address first, then each backup while the server doesn't respond (no connection, a time-out, a server error). Each address has up to 8 seconds to connect and its share of about 45 seconds, never less than 12 seconds, so the whole try takes up to 75 seconds with several backups, and a main address that never answers leaves time for the backups. From the main address, a refusal, a missing page, too many requests or a certificate problem is that server's answer and stops there; a backup that is gone (a missing page) or fails its certificate moves on to the next. A playlist with no backups keeps its earlier time-outs; with no network at all, it says "You're offline" rather than trying every backup. While a backup is in use, the playlist's card in Settings says "Answered by backup 2". The next launch tries the main address again first.
- **Streams that switch server (Server Sign-In):** channels, stations, films, episodes and catch-up move to the next address when the server stops responding, before or during playback, after one more try. A live channel first tries to pick up again where it was; a film or catch-up programme goes on from the same moment, even after a second move. Once it plays, a note names the server in use for a few seconds ("Switched to backup 1", or "Switched to the main address"). A stream the server says is missing stays where it is, since another address of the same service wouldn't have it either.
- **The session stays on the server that answers (Server Sign-In):** once a backup is in use, channel changes, the guide, catch-up and posters and logos on the provider's server go to it first, rather than waiting for the main address again each time. Each guide request has up to 15 seconds a server.
- **A clearer Add Your Playlist:** on TV, Hello and Add Your Playlist open on three large choices: Enter your server details, Send from ElBee Player on your phone or Mac, and Try the Demo. The form then asks for what most providers give, in order: server address (with "Add a backup address" under it), username, password and an optional name, then Sign In, the one amber button. "Have a full link? Paste it" and "Use an M3U playlist link instead" sit under Sign In. Fields are labelled boxes, and other buttons are outlined or plain words, so nothing that is a button looks like a field. The phone's Hello and form follow the same order.
- **Send details that aren't on the phone yet:** when a TV's code opens ElBee Player on a phone, Send to the TV also offers "Enter new details to send": the Add Your Playlist form, sent to the TV, with "Also save this playlist on this phone" ticked. A phone with no playlists goes straight to it.
- **A clear question when a playlist arrives (TV):** a playlist sent from a phone or Mac now asks "Add this playlist?" in its own dialog, with the playlist's name, the device that sent it and two clear buttons: Add playlist and Don't add.
- **A countdown for the TV's code:** the send screen shows one line, "Waiting for your phone or Mac · code expires in 1:52", and New Code once it runs out.

### Changed
- **Sending a playlist keeps its backups:** Send to Another Device sends a playlist's backup addresses, and a received playlist keeps them. Before, both ways left them out.
- **Filling in from a full link is under Sign In:** it is now "Have a full link? Paste it", as most providers give a server address, username and password. The Server Sign-In and M3U tabs give way to "Use an M3U playlist link instead".
- **Home's sport is your country's:** the sport row shows one country's sports channels: your Preferred Country, or else your device's region when it speaks one of your languages, or else the country with the most sport in them. It is called This Morning, This Afternoon or This Evening, after when most of its games are.
- **The TV Guide's Back goes to now first (TV):** Back from later or earlier in the guide returns to now; Back again leaves the guide.
- **Re-Lock After starts at 15 minutes** for a new Parental Controls lock.
- **Settings for the other kind of device are hidden:** rows that only work on a TV no longer show on a phone, and the other way round.
- **Empty pages left out:** Movies, Series and Radio are left out when the library has none, and TV title pages no longer say "No rating available".

### Fixed
- **Short films and episodes finish:** where a title got to is now also kept when it ends and when you close the player or move on, not only every 5 seconds. A title under about a minute that played to the end now counts as watched and leaves Continue Watching, and closing the player no longer loses the last few seconds.
- **Locked categories keep their size to themselves:** while Parental Controls is on, a locked category's name shows no count of channels or titles, on its category word, in the category list and under Locked Categories. The count comes back once its lock is taken off.
- **Home stays still (phone):** Tonight's guide slice keeps its own clock, so the rest of Home no longer redraws every minute.
- **"Press OK to watch" stays whole (TV):** in the TV Guide's narrow card beside the mini-player, a long time span now shortens before the hint does.
- **The D-pad leaves a text field (TV):** after the keyboard's own Back, Right at the end of the text (or Left at the start) moves on to the next field, so Username to Password works with the remote alone.
- **Addresses with a password stay private (phone):** an M3U, guide or backup address that carries a password is no longer kept in the app's saved screen state; like the password, it is typed again if the app is closed by the system.
- **TalkBack:** each backup address field is read out by its number with any problem it has, the playlist's card reads as one item and says when a backup answered, and "Switched to backup 1" is read out when it appears.

## v0.3.18: Settings That Stay Put, and a Tidier Home (26 November 2026)
This update keeps a playlist's favourites, history and settings when you change its details, counts a short film as watched only near its end, tidies Home and the TV Guide, and (with 0.3.17) invites you to help test ElBee Player on Google Play.

### In short
- Editing a playlist's server, username or M3U link now keeps its favourites, history, resume points and category settings.
- A film or episode now counts as watched only when you're near the end, however short it is.
- On a phone, the bar behind the buttons at the top of Home is solid, and your playlist's name has more room.
- On TV, the TV Guide keeps the LIVE mark and more of the channel's name.
- A category's channel count now matches the channels it lists, with a channel's versions counted once and locked categories left out.
- Home may show a short invitation to help test ElBee Player on Google Play; you can hide it for good.

### Fixed
- **Editing a playlist keeps its lists and settings:** a playlist's favourites, history, resume points, category settings (Show Content In, locked categories) and stored library were kept under its sign-in details, so a new server, username or M3U link in Edit... left them behind and Show Content In went back to All Languages. Editing a playlist now keeps them all, as on the Mac. Locked categories and category settings carry over while the provider's categories stay the same: after switching between Server Sign-In and M3U, or to another provider, check your locked categories in Parental Controls. A playlist added later with the old details starts afresh, apart from the edited one. Anything already lost to an earlier edit stays lost.
- **Watched means near the end:** a title counts as watched at 92% through, whatever its length. Before, a film under 1½ minutes counted as watched almost at once.
- **The TV Guide's info line (TV):** LIVE, more of the channel's name and the times keep their room; the progress bar takes what is left.
- **The playlist's name at the top (phone):** the page title takes only the room it needs, so the playlist's name gets the rest, and a name of 20 letters fits instead of showing as "My Pla...".
- **Channel counts match the list:** a category said 12 channels but listed 6 when each channel came in two versions. With Combine Channel Versions on, every channel count (the category list, the page header, All Channels, Manage Categories and the playlist's total) now counts a channel's versions once. All Channels' count and the playlist's total leave out the channels of locked categories, as the list does, and the total counts Live TV's channels only, not radio stations.
- **No gap under the banner (phone):** on a day with no sport, or with no invitation, Home no longer leaves an empty space under the banner.

### Changed
- **A solid header on Home (phone):** the bar behind the top buttons is solid instead of see-through, and it comes in only as the banner's words reach it, so the picture stays at full strength until then.
- **Build names (test builds):** a test or debug build shows "0.3.18 (Test build)" or "(Debug build)" in Settings and on the loading screen instead of "0.3.18-test".

### New (from 0.3.17)
- **An invitation to the Google Play test:** a line on Home, under the banner, while the signed update feed carries it. On a phone, Join the test opens the test's page in the browser and ✕ hides it for good; on TV, OK shows the address as a code to scan, with Not now and Don't show again. Only the website's copy of the app shows it.

## v0.3.17: Help Test ElBee Player on Google Play (26 November 2026)
This update adds an invitation on Home to help test ElBee Player on Google Play, and you can hide it for good.

### In short
- Home shows a short invitation to join the test of ElBee Player on Google Play, for as long as the test runs.
- On a phone, Join the test opens the page in your browser; on TV, the invitation shows a code to scan with your phone.
- The Google Play copy installs over this one, and your playlists stay.
- Tap ✕ on a phone, or choose Don’t show again on TV, and it won’t come back.

### New
- **An invitation to the Google Play test:** a line on Home, under the banner, between two faint rules (no card). On a phone it has Join the test, which opens the test's page in the browser, and ✕, which hides it for good. On TV it sits under Tonight; OK opens the address as a QR code and in words, with what joining needs (a Google account and an Android phone or Google TV), Not now and Don’t show again.
- **Switched on and off from the update feed:** the invitation shows only while the signed update feed carries it and until its last day, so it can be taken away without an update. A feed without it, or with a mistake in it, shows nothing and never affects updates. Only the website's copy of the app shows it; the Google Play copy never does.

## v0.3.16: Channel Up and Down, and a Quieter Look (25 November 2026)
This update lets you change channel with Up and Down on a TV remote, gives the app calmer neutral colours with one heading style throughout, puts every channel logo on a tile that suits it, and fixes a number of things on TV and phone.

### In short
- On TV, press Up or Down while a live channel plays to go to the next channel in its category; hold OK for a list of the channels.
- The app's dark and light colours are now neutral greys instead of blue-greys, so pictures and logos keep their own colours.
- Every page and section heading uses the same tall lettering, and times and numbers line up from row to row.
- Each channel logo sits on a light or dark tile, whichever it reads best on.
- On phones, Sign In sits right under the fields it needs, and buttons on TV and phone have squared corners.

### New
- **Channel up and down (TV):** with the controls hidden on a live channel, Up and Down step through the channel's Live TV category, with a banner naming the channel; the remote's channel keys do the same at any time. Holding OK, or Channels in the controls, opens a quick list of the category's channels. A locked category is skipped. Close Video moves into the controls, clear of the broadcaster's logo; Back still goes to the mini-player.
- **Remind Me in the TV Guide (TV):** a programme still to come has Remind Me in its options.

### Changed
- **Neutral colours:** the dark pages and cards are neutral greys, and Light mode is a neutral paper. Every pairing of words and page was measured again and still passes; the amber is unchanged. Home and Live TV sit on the plain page, with no coloured glow behind them.
- **One heading style:** every page name and section heading on TV and phone uses the app's tall heading lettering, including the TV Guide, Movies, Series and Home's rows on TV, and the lists under the phone player.
- **Times that line up:** clocks, programme times, durations, counts and channel numbers use figures of one width, so they line up and don't shift as they change.
- **Logo tiles:** each channel logo sits on the light or dark tile it reads best on, everywhere logos show, including On Now, Radio and Search.
- **Focus (TV):** the focused item wears a crisp amber ring with no glow around it.
- **Live TV rows (TV):** channel rows sit on the page with a faint line between them.
- **No sparkles:** Home's banner says NEW RELEASE in plain lettering, and Recently Added has its own symbol.
- **Squared buttons:** Sign In, Play, Watch and the other buttons have squared corners instead of round ends, on the phone and on the TV's Home banner.
- **Float Video When Leaving the App (TV):** now off unless you turn it on, so a video no longer floats by itself when you leave the app on a TV. Phones and tablets keep it on, and a choice you've already made stays.
- **Add Playlist (phone):** Sign In sits right under the fields it needs; the name and guide address are under More Options, which opens by itself when either has something in it.
- **Hello (TV):** the code is bigger, and the words say the phone needs the ElBee Player app and how to use it.
- **Title pages (TV):** the buttons wrap to a second line instead of squeezing Play In… to nothing, and seasons are words with an underline.
- **TV Guide (TV):** the now line never crosses a programme's title, and narrow programmes show only their start time.
- **One Subtitles control (phone):** the player has one set of Subtitles and Audio buttons, on the picture.
- **Search (TV):** before you type, a note says what Search finds.

### Fixed
- **Red in Light mode (phone):** LIVE, the TV Guide's now line and the favourite heart are a deeper red in Light mode, so they read clearly on the light pages.
- **Film and series counts (phone):** Movies and Series count every title once, and All Films shows once in the list of categories.
- **Back to the series you opened (TV):** Back from a series returns the Series grid to its poster.
- **Series while loading (TV):** two rows of empty poster cards show while a category's list arrives, never a blank page.
- **Posters while loading (TV):** a poster that's loading or can't load shows one clean card with the title and year.
- **Logos while loading:** a channel's initials stay faint while its logo loads and go once it has.
- **TV Settings beside the mini-player (TV):** the rows keep their width and end above the mini-player.
- **Down on a series page (TV):** Down from any button lands on the season on show.
- **Category counts (phone):** counts over a thousand have a thousands separator.
- **Buffering (phone):** the channel or title shows under the buffering bar, so a black picture says what it's waiting for.

## v0.3.15: Clearer and Quicker (25 November 2026)
This update makes search much faster on big libraries, shows programme times the way your device's clock does, makes TV pages and the phone guide easier to read, and fixes a handful of things behind the scenes.

### In short
- Search answers in a fraction of the time on very large libraries.
- Programme times follow your device's clock: 12-hour (9:40 PM) or 24-hour (21:40).
- On TV, a film playing while you browse Live TV shows in the page's own picture, with nothing on top of it.
- The phone TV Guide shows each channel's name, and TV Home's banner words stay readable over bright pictures.
- In Light mode, amber words, underlines and progress lines are deeper shades that are easier to see and read.

### Changed
- **Times in your device's format:** programme times in lists, the TV Guide, the player, Tonight and the reminder card follow the device's 12- or 24-hour setting, like the clock at the top.
- **A film on Live TV (TV):** a film or episode playing while you browse Live TV shows in the page's own picture, and Now Playing opens it full screen. Before, a small player sat over an empty picture.
- **Channel names in the phone guide:** held upright, the guide's channel column shows each channel's name under its logo, on up to two lines.
- **Readable banner (TV Home):** the shade behind the banner's words is deeper, so they stay readable over a bright picture.
- **Clearer Light mode:** in Light mode each use of the accent has its own shade, so it stands out from the page: filled buttons stay honey amber with dark words, underlines, progress lines and rings are a deeper amber, and amber words, dialog buttons and warnings such as "Remove…" are darker still, so they're easy to read. Settings' coloured tiles pick a dark or white symbol, whichever reads better. Dark mode is unchanged.
- **Skip Interval's words:** its description says it sets how far the skip buttons, and Left and Right on a remote, jump.

### Fixed
- **Faster search:** a search reads only the search index, not every title in the library; on a library of nearly 600,000 titles it went from about 1.4 seconds to 0.1 to 0.4 seconds.
- **Up Next and History:** an episode Up Next gets ready is added to History only once it starts playing, so one you skip never shows there.
- **Smoother playing:** working out what to play next, the next or previous episode, or why something can't play happens off the screen's own work, so pages no longer stutter while it's worked out.
- **A guide download that breaks off:** if a guide stops part-way, the guide you already had is kept instead of being replaced by half of one, for as long as it still covers now; once it doesn't, what arrived is used, so one guide address that never answers can't leave the guide empty. A compressed guide that unpacks to an unreasonable size is refused.
- **Episode lists:** the app keeps fewer series' episode lists in memory, always keeping the series you're opening and the one playing.
- **Erase All Content and Settings:** also clears reminders, the learnt teams, the saved categories, the guide's channel files, picture caches and remembered formats. Removing a playlist also forgets its languages, category rules and last channel.
- **Updates:** an update is only downloaded over a secure (https) address.
- **Guide addresses in a playlist:** a playlist's own guide addresses must be web addresses (http or https), unless the playlist is a file on the device.
- **Quieter logs:** details of what failed are written to the device's log only in test builds.
- **TV Guide's short programmes (TV):** a focused programme of 30 minutes or less keeps the row's height, so its progress line no longer runs through the times.

## v0.3.14: Back Where You Were (25 November 2026)
This update brings you back to what you were watching on TV Home, keeps every live match somewhere on Home, lets you clear the teams the sport row has learnt, and tidies a few words.

### In short
- On TV, Back from full screen returns Home to the card you played, instead of the banner at the top.
- A live match that Home's sport row has no room for now shows in On Now, so it's always somewhere on Home.
- Settings, Live TV has Clear Learnt Teams, to forget the teams the sport row puts first.
- On TV, Recently Watched sits right after the current category above the channel list.
- Signing in on a TV goes from the server address straight to the username.

### New
- **Clear Learnt Teams:** in Settings, Live TV, on TV and phone. Home's sport row learns the two sides of each match you watch or set a reminder on and puts their matches first; this forgets them all. It shows how many it has learnt and is greyed out when there are none.

### Changed
- **Recently Watched one press away (TV):** the words above Live TV's channel list show Recently Watched straight after the current category, as on phones. Before, they showed the next four categories in the list, so Recently Watched never appeared there.

### Fixed
- **Back to the card you played (TV):** Back from full screen returns Home to the card you started from (the banner's Play, On Now, any row, or the sport row), with the page and the row scrolled as they were.
- **Every live match on Home:** On Now leaves out only the matches the sport row shows. Before, it left out every match on a sports channel, so one the sport row had no room for showed nowhere.
- **Signing in on a TV:** Down from Server address, or the keyboard's Next, now goes to Username; it skipped to Password.
- **Make It Yours words:** with only Country or only Languages to show, the page says "We've filled this in" and "You can change it later", not "these" and "both". On TV, the note about downloading only these languages shows only when Languages does.
- **"1 channel":** a category or playlist with one channel says "1 channel", not "1 channels", on phones.

## v0.3.13: Recently Watched (24 November 2026)
This update adds a Recently Watched category to Live TV and the TV Guide, opens channels on phones with a single tap, and makes Home's sport row steadier and better at picking your matches.

### In short
- Live TV and the TV Guide have a Recently Watched category, next to All Channels: the channels you've watched lately, newest first.
- On phones, tapping a channel in Live TV opens it full screen straight away.
- On TV, Back from full screen returns Live TV to the category and channel you were on.
- Progress bars fill as one solid line.
- Home's sport row no longer closes the app on some guides, and keeps your country's sports and national teams in front.

### New
- **Recently Watched channels:** a category beside All Channels in Live TV and the TV Guide, on TV and phone, lists the live channels in your History, most recent first. It follows History as you watch, clearing History empties it, and you can make it your Default Channel Category (Settings, Live TV).

### Changed
- **One tap to watch (phone):** a channel tapped in Live TV opens the full player at once, instead of a picture at the top of the page that needed a second tap. Back or a drag down takes it to the mini-player, as on every other page.
- **Solid progress bars:** a bar's fill is one unbroken line; the quarter marks show only on the part still to come.

### Fixed
- **Sport row and some guides:** a guide that lists the same programme twice under two names no longer closes the app on Home.
- **Your country's sports stay on the row:** other sports only fill the places your country's own leave, so a busy evening of another sport can't push them off.
- **National teams:** a region that shares a country's name (a state or county called "New …", "South …" or "Western …") no longer counts as that country's national team.
- **Your teams:** a team is learnt without the league name or kick-off time around it, and only counts when it's a whole side of a match, so a common word in a team's name doesn't bring every match with that word to the front.
- **Events categories:** an events or pay-per-event category of films, music or shows is no longer read as sport, so its programmes stay in On Now.
- **Back to where you were (TV):** Back from full screen returns Live TV to the category you were on and to the channel you played, instead of the default category's first row.
- **Send to TV, code mode:** pressing They Don't Match very quickly tells the sending device the codes didn't match, instead of saying the code had expired.

## v0.3.12: Sport today (24 November 2026)
This update turns Home's Tonight row into the day's live and coming sport, ranked for your country and your teams, and makes Live TV on phones simpler to read.

### In short
- Home's Today row (Tonight after 5 pm) shows the day's live and coming sport from your playlist, one card a match: tap or press OK on a live one to watch, or on one to come to be reminded.
- Your country's favourite sports come first, and so do its national teams' matches, in every sport.
- Matches of teams you've watched or asked to be reminded of come first, and your own sports channels are preferred.
- On Now no longer repeats a match that the sport row already shows.
- Live TV on phones goes straight to the channel list, and channel numbers no longer repeat on All Channels.

### Changed
- **Sport on Home:** the Today row (Tonight from 5 pm) lists live and coming events from your playlist's sports categories for the rest of the day, read from the guide and from event channels named for their match. What's on now comes first; highlights, repeats and studio shows are left out.
- **Ranked for you:** after what's on now, matches of your teams come first, then your country's national teams (any sport), then the rest by start time, your country's main sports first. Your teams are the sides of matches you watch or set a reminder on from the row; they're kept on your device only.
- **Your sports channels first:** sports channels in your Favourites and History are read first, and a match on several channels shows on the one you use.
- **Simpler Live TV (phone):** the guide slice above the channel list is gone; each row already shows what's on, how far through it is and what's next, and the TV Guide has the timeline and Remind Me.

### Fixed
- **On Now and sport:** On Now leaves out a channel showing a match the sport row already has, and fills its place with another of your channels.
- **Channel numbers:** a list whose numbers repeat (providers that number each category from 1) shows no numbers, on Live TV and in the TV Guide; a single category still shows its own.

## v0.3.11: Smoother on TV (24 November 2026)
This update makes Home on TV much smoother, especially on streaming sticks, and keeps films and series in full view beside the small picture.

### In short
- Home on TV moves smoothly: scrolling and moving between rows no longer stutters on streaming sticks.
- Movies, Series, their search and Recently Added keep five posters across beside the small picture of what's playing.
- Tonight and On Now mix your country's channels from all its categories, instead of filling up from one.
- The loading screen's words no longer cover the version number.

### Fixed
- **Smoother Home (TV):** the page's glow and the banner's picture are drawn once and reused as you move, instead of being painted afresh on every frame or every scroll. On a streaming stick, moving around Home went from about 20 frames a second to mostly full speed.
- **Grids beside the small picture (TV):** Movies, Series, their search and Recently Added run on behind the small picture, like Home's rows; the poster you're on always stays clear of it.
- **Your country's channels:** Tonight and On Now take a few channels from each of your country's categories in turn, general ones before sport and events, so one category can't fill every place.
- **Loading screen (TV):** while the loading steps fill the foot of the screen, the version number moves to the top right-hand corner.

### Changed
- **Faster from the start:** ElBee Player now ships with its pages compiled ahead of time, so they run at full speed once your device has set it up after installing or updating.

## v0.3.10: Your channels first (22 November 2026)
This update makes Live TV, the TV Guide and Tonight open on your own country's channels again, smooths out installing updates, and can open ElBee Player when your TV starts.

### In short
- Live TV and the TV Guide open on your country's channels again, never on an empty category.
- Tonight on Home shows your channels: favourites, those you watched lately, then your country's channels with a guide.
- From the next update on, installing one shows an Updating page, and ElBee Player opens again by itself once it's in.
- New in Settings › General: Open at Startup opens ElBee Player when your TV or streaming stick starts up.
- On TV, rows run on behind the small picture of what's playing instead of stopping short of it.

### Fixed
- **Live TV and the TV Guide open where they should:** a category with no channels is never where they open. A category named only for your country, such as "UK", comes after your country's other categories, and On Now and Tonight use its channels only when there are no others: some providers fill it with another country's channels.
- **Tonight shows your channels:** Tonight on Home (TV and phone) shows the channels On Now picks for you, rather than the first category in your provider's order, which could hold channels with no guide.
- **Home's background (TV):** the banner's picture fades away as you scroll down, leaving the page's own glow behind the rows.

### Changed
- **Updating ElBee Player:** after you choose Install Update, a page says the update is going in, and ElBee Player opens again by itself afterwards (up to Android 9, or later where it may display over other apps; otherwise it says to open it from your apps). Cancel in Android's installer brings the prompt back with nothing changed. You'll see it from the update after this one.
- **Rows beside the small picture (TV):** Home's rows, Search's rows and a series' episodes run to the edge of the screen and pass behind the small picture; the one you're on always stays clear of it.
- **The version on loading screens:** every launch and loading screen shows the installed version in its bottom-right corner.

### New
- **Open at Startup:** Settings › General › Startup. ElBee Player opens once your device has started up. On newer devices, turning it on asks you to let ElBee Player display over other apps, which is what lets it open by itself.

## v0.3.9: Smoother browsing (22 November 2026)
This update fixes what got in the way after the new look: the small picture no longer covers what you're browsing, posters show as soon as you open a category, and TV Settings fit far more on a screen.

### In short
- On TV, the small picture of what's playing now sits beside Home, Movies, Series, Recently Added, Search and film and series pages instead of covering them.
- Posters and the background glow appear as soon as you open a category in Movies or Series, without scrolling first.
- In the full-screen TV player, Back hides the controls first; press it again to leave full screen.
- TV Settings show one line per setting, so you scroll far less; what a setting does shows at the foot of the screen.
- Tonight and On Now on Home find your own country's channels again.

### Fixed
- **Room for the small picture (TV):** while something plays in the corner, Home, Recently Added, Movies, Series, Search and film and series pages end short of it, so it covers no posters, words or rows. Movies and Series show three posters across beside it, at the same size, and five again when it closes.
- **Posters on opening a category:** Movies and Series (TV and phone) draw every poster and the glow as soon as a category opens, instead of blank cards until you scrolled.
- **Tonight and On Now for the UK and US:** Home's guide and On Now row show your country's channels again when your provider writes the country as UK or USA.
- **Live TV's words under the picture (TV):** they describe what's playing, under NOW PLAYING, rather than the channel you happen to be on in the list. With nothing playing they follow your move as before.

### Changed
- **Back in the TV player:** with the controls showing, Back hides them and the picture stays full screen; Back again leaves.
- **TV Settings in one line each:** each setting is its name with its value or switch on the right, on the page with a faint line under it. What it does, and the detail behind the "i", show in the line at the foot of the screen while it's selected.
- **The seek bar (TV):** selected, it grows thicker and brighter with a soft halo round its dot, instead of a ring and glow round the whole bar.

## v0.3.8: A fresh look (22 November 2026)
This update gives the whole app a new look on phone and TV, puts tonight's programmes on your Home page, and lets the room take its colour from what you're browsing, with nothing taken away.

### In short
- Home now shows Tonight: what's on and what starts in the next two hours, on a timeline with a red line at now. Tap or press OK on something that hasn't started and ElBee reminds you a minute before.
- The glow at the top of Movies and Series takes its colour from the title you're on.
- Movies and Series open on all your films or series at once, and you can search them by name right on the page.
- Setting up is shorter: three steps from hello to your library, with your country and languages guessed for you.
- Pages are calmer: fewer boxes and pills, big channel numbers, and clearer words for categories and buttons.

### New
- **Tonight on Home:** your country's first channels on a two-hour timeline with quarter-hour ticks and a red now line. What's on plays at once; something to come offers Remind Me, and a card with Watch shows a minute before it starts. Reminders stay on this device only, and last when the app is closed and opened again. On the phone the evening scrolls sideways and See All opens the TV Guide.
- **The room follows the picture:** on Movies and Series the soft glow at the top of the screen takes its colour from the poster you're on (TV) or the featured title on show (phone), and changes slowly. Text, buttons and focus keep their own colours.
- **Tonight on Live TV (phone):** the same two-hour timeline sits above the channels, for the category you're looking at.
- **All Films and All Series:** Movies and Series start on every category at once (hidden and locked categories are left out until unlocked).
- **Search Films and Search Series:** type a name in the box at the top of Movies or Series and the matching titles fill the grid; the category list still narrows as you type. On TV, Back from a film you found brings you back to the results.
- **Now Playing beside the clock (TV):** while a video plays in the small picture, its name sits in the top line next to the time, and a library update shows there too instead of a panel at the foot of the page.

### Changed
- **A new look everywhere:** deep midnight-blue pages with honey-amber for what you can press, a condensed display face for titles and numbers, and quarter-hour ticks on every progress line.
- **Setup in three steps:** Hello (scan the code from your phone, or enter it on this TV), Make It Yours (country and languages, guessed from your device and easy to change), then your library loads straight into Home.
- **Live TV:** categories are words with an amber underline instead of pills, channel numbers are large, and rows sit on the page with only the playing channel lifted.
- **TV Guide:** big channel numbers, the category as amber words, and programmes too short for a readable title are left empty until you move onto them.
- **Movies and Series on TV:** five posters across on every TV.
- **Buttons on TV:** squared-off corners, and the main button of a step in capitals.
- **Phone pages:** Movies, Series, Live TV and the TV Guide use underlined words for categories, seasons and days; Live TV rows sit on the page with the number large.
- **A playlist on a bare address** is called "My Playlist" until you rename it.
- **Preferred Country first:** Live TV and the TV Guide open on your country's first category unless you chose another, and Home's Tonight and On Now show your country's channels.
- **Settings on TV:** the tabs run down the left, each tab's settings are in groups with headings, and the focused setting's help is in a line at the foot.
- **Settings on the phone:** each area has a solid coloured tile for its icon.
- **Now Playing keeps the screen on (phone)** while anything is on it, paused or radio included. Elsewhere the screen sleeps as usual and the programme keeps playing: Pause When Screen Locks is now off unless you turn it on.
- **Featured titles on phone Movies and Series** show one whole card at a time that snaps into place as you swipe.

### Fixes
- **Add a playlist on TV:** Back closes the larger code screen and returns to the form, and a declined send closes the screen as Back does.
- **Phone player:** in portrait with the guide below, the controls stay put instead of hiding while you read; one tap on Full Screen is enough.
- **Phone Home:** the buttons at the top stay readable over a bright picture.
- **TV:** the small picture no longer sits over the clock.
- **TV Guide and Tonight:** the red now line is drawn over the programmes, not hidden behind them, and stops at the last row.
- **Add a playlist on TV:** Sign In sits right under the password, without scrolling.
- **TV pages beside the open side menu** fade under it, so the menu's names stay readable.
- **TV setup lists:** the first language or country isn't cut off at the top when it has focus.
- **Phone player:** the buttons over the picture fade after a few seconds in portrait too, so they no longer cover the top of the video; tap the picture to bring them back.
- **Phone player:** Back from Full Screen returns to Now Playing, upright, instead of jumping to the small player while the phone turns.
- **Phone Series:** the back button no longer sits over the title's words.

## v0.3.7: Preferred Country everywhere (21 November 2026)
This update puts your chosen country first across the whole app, and the phone now names the TV or Mac you send to.

### In short
- Country First is now called Preferred Country, and it sits beside Show Content In under Settings › Playlists › Languages.
- Your country's channels and titles now come first in Live TV, the TV Guide, Films, Series, Catch-Up, All Channels and the rows on Home.
- If your playlist has more than one country, setting up asks which country you prefer, and people already using the app are asked once.
- When you send a playlist from your phone, it now says the name of the TV or Mac, such as "Send to Living Room".

### Changed
- **Preferred Country everywhere:** one ordering rule now covers every list on phone and TV: your country first, then countries that share its language, then the rest. Pinned rows such as All Channels stay at the top. The setting keeps your earlier Country First choice.
- **Asked when it matters:** a set-up step after Choose Your Languages appears only when the playlist has categories from more than one country; Continue needs a choice and Skip keeps the provider's order. On TV the list has the remote's focus straight away.
- **Send to a named device:** the phone asks the TV or Mac for its name and uses it on the way ("Send to …", "Added to …", "… didn't add the playlist"), with general words if it has none.

### Fixes
- **TV mini-player:** a test now checks that the mini-player can be reached with the remote and that OK opens full screen.
- **README:** new screenshots of the TV Home and phone Live TV.

## v0.3.6: Send to your TV or Mac (21 November 2026)
This update gets the phone ready to send a playlist to a Mac as well as a TV.

### In short
- On your phone, Send to TV is now Send to Another Device, because ElBee Player for Mac 0.43.0 can receive a playlist too.
- Can't scan? Find Devices on This Wi-Fi lists your Macs beside your TVs.

### Changed
- **Send to Another Device:** a playlist's menu on the phone says Send to Another Device instead of Send to TV. Point the camera at the code on a TV or on a Mac (File › Add from Your Phone on the Mac), or find either on your Wi-Fi. The words on the way say "the other device" rather than "the TV".
- **On the TV:** the Add from Your Phone or Mac screen now tells Mac users to choose Send to Another Device.

## v0.3.5: A cleaner start, and clearer refresh messages (20 November 2026)
This update tidies the app's opening on newer phones, says why a refresh failed, and removes a TV setting that did nothing.

### In short
- On newer Android phones, the app opens on its own logo, without the phone's rounded icon appearing first.
- When a refresh fails, the message now says whether your provider answered with an error, stopped sending, or couldn't be reached.
- On TV, Settings no longer shows Appearance, which had no effect there.

### Fixes
- **Opening:** on Android 12 and later, the phone's starting screen is the app's dark background with no icon, then the ElBee logo and name, so nothing switches.
- **Refresh messages:** a provider's error, a download that stopped, and a provider that couldn't be reached each have their own words; Copy Diagnostics Summary also records a refresh that failed at sign-in.
- **TV Settings:** Appearance is gone from the TV, whose look is always dark; phones keep it.

## v0.3.4: Your country first (20 November 2026)
You can now choose a country whose categories come first everywhere, ahead of every other country's.

### In short
- Settings › Playlists › Country First puts the country you choose at the top of Live TV, the TV Guide, Movies, Series and Catch-Up.
- Categories from other countries that share its language come next, then everything else.
- Choose None to go back to your provider's order.

### Country First
- **Your country at the top:** the categories whose names start with the chosen country (such as "UK|", "GB|") are listed first, in their usual order; then those of countries with the same language (for the UK: the US, Australia, Ireland, New Zealand); then the rest. All Channels stays first.
- **Everywhere categories are listed:** Live TV, the TV Guide, Movies, Series and Catch-Up, on phones and TVs; country headings follow the same order.

## v0.3.3: Refreshes that try again (20 November 2026)
This update helps very large playlists finish refreshing when the provider briefly refuses partway through.

### In short
- Refreshing a very large playlist now tries again when the provider briefly refuses partway through, instead of stopping.
- If a refresh still fails, Copy Diagnostics Summary says what the provider answered.

### Fixes
- **Trying again:** a list that the provider refuses partway through (too many requests, or a connection limit) is fetched again, up to three times, as for a server error.
- **Diagnostics:** a failed refresh shows the provider's answer, such as "Server error (HTTP 429)", instead of a shortened internal name.

## v0.3.2: Categories that open at the top, and languages that stick (20 November 2026)
This update fixes changing category on TV, playlists showing every language after a switch, and refreshes of very large playlists.

### In short
- On TV, a new Films or Series category opens at its top, with its posters showing straight away.
- A playlist you switch to shows only the languages you chose for it, downloading its lists again if they were stored with another choice.
- Refreshing a very large playlist waits longer for a slow server before giving up.

### Fixes
- **A new category opens at the top:** on TV, Films and Series no longer keep the last category's scroll position, and the new category's posters load without a scroll.
- **Languages after a switch:** a Server playlist whose stored lists include languages it no longer shows downloads them again when it opens (once per launch).
- **Patience with large playlists:** a refresh now waits up to 2 minutes for the server to send more, as long as the connection itself waits, instead of 1 minute.
- **Diagnostics:** the summary now says how the last refresh ended, and why if it failed.

## v0.3.1: A steady TV Guide (20 November 2026)
This update stops the TV Guide flickering between programmes and "No programme information".

### In short
- The TV Guide no longer flickers every couple of seconds between the programmes and "No programme information", on TV and on phones.

### Fixes
- **A steady Guide:** working out where the timeline opens no longer loads every channel in the category, which kept pushing the channels on screen out and back in. Fixed on TV and phone.

## v0.3.0: Send a playlist to your TV, and guides that fit (20 November 2026)
You can now send a playlist from your phone to your TV instead of typing it with the remote, and choose which guide each channel uses.

### In short
- On TV, choose Add from Your Phone or Mac when adding a playlist, then scan the code with your phone's camera, or open the playlist on your phone and choose Send to TV.
- A playlist can use another guide (an XMLTV link) in place of the provider's, and you can match any channel to a guide channel by hand from its menu.
- Settings › Playback › Play In lets you play live TV or films and series in another installed player, or ask each time.
- A new Match Frame Rate setting switches a TV to the frame rate of what you're watching while it plays full screen, where the TV allows it.
- Channels without a guide can now be rewound up to an hour, and the bar shows how far behind live you are.
- The Guide is easier to read, the screens for adding and choosing a playlist are clearer, and on TV the date and time are at the top right of every page.

### Send to TV
- **Add from Your Phone or Mac:** when you add a playlist on the TV, it shows a code to scan and a 6-digit code. Scanning opens ElBee on the phone; or choose Send to TV on a playlist and pick the TV. Both screens show the same code, so you can check it's your TV before the playlist is sent.
- **Only while the screen is open:** the TV listens for a playlist only while that screen is showing, only from a phone or Mac on the same Wi-Fi, and stops as soon as you leave it.
- **Your device's name:** the TV shows the name you gave your phone, so you know who sent it.
- **Ready to try again:** if the playlist's server doesn't answer, the TV keeps the details filled in so you can try again.

### Guide
- **Use Another Guide:** add an XMLTV link to any playlist, on the Add and Edit forms. It replaces the provider's guide. If it can't be loaded, the provider's guide is used for that time and Diagnostics says so. The link is stored securely with the playlist's other sign-in details.
- **Match Guide Channel…:** long-press a channel on the phone, or press Menu on the TV, to search the guide's channels and pick one, or choose No Guide for This Channel. Your choices are kept when the playlist refreshes. Use Automatic Match undoes one; Clear Channel Matches on the playlist's Edit page undoes them all.
- **Better automatic matching:** channels are matched to the guide by the same rules as ElBee on the Mac.
- **Guide Time Offset:** move a playlist's guide earlier or later by whole hours, up to 12 either way, for guides in the wrong time zone.

### Other players
- **Play In:** choose ElBee, another installed player or Ask Each Time, separately for Live TV and for Films & Series. Play In… is also on film and episode pages, and in the player Continue in… (films and episodes) or Open in… (live channels) hands what you're watching over.
- **Picking up where you left off:** when the other player says where you stopped, Continue Watching picks up from there.
- **Privacy:** the first time, a short note explains that the other app gets the stream's address, which includes your sign-in details, and may keep it in its history. ElBee only looks for players that can play video; it doesn't list your other apps.

### Playback
- **Match Frame Rate:** in Settings › Playback › Player, off by default. While a player is full screen, the TV is asked for the mode that suits the stream (25 frames a second goes to 50 Hz, films at 24 to 24 Hz), and the usual mode comes back when you leave full screen. A TV's own setting of Never is respected.
- **Rewind without a guide:** a live channel with no guide can be rewound up to the last hour, as far as the provider allows. The bar ends at live and says how far behind you are, such as "BEHIND LIVE 2 min".

### TV
- **Date and time:** at the top right of every TV page, in your device's date order and 12- or 24-hour clock.

### The Guide's look
- **Easier to read:** channel names show with their number and logo on up to two lines, programmes have more room, the line for now is drawn behind the programmes instead of over them, and the Guide opens at the first programme instead of empty time. Channels with no listings show a quiet empty slot.
- **Header:** just the title and the category; the time is at the top right as on every TV page.

### Adding and choosing a playlist
- **One clear message:** a playlist that can't be opened shows what went wrong on its own row, with Try Again, Edit… and Remove….
- **Choose a Playlist:** each playlist is a card with its own badge, its name on up to two lines and whether it's a Server or M3U playlist. On TV the cards sit in a row: OK opens one, and holding OK or pressing Menu offers Edit… and Remove…; a playlist that can't be opened shows why, and OK tries again. On the phone, Edit… and Remove… are under the card's More button and Add Playlist… stays at the bottom.
- **Tidier sign-in form:** on TV the form is laid out in two balanced columns.
- **Easier to see:** the selected button on TV has dark text on the bright fill.

## v0.2.0: Home Screen on TV, and sealed playlist details (19 November 2026)
Your saved playlists' links and sign-in details are now locked to this device, and on TV you can choose what Home shows.

### In short
- Your saved playlists' links, usernames and guide links are now locked with a key that never leaves this device, like their passwords already were.
- Settings › Playlists shows only where each playlist is from, not its whole link.
- On TV, Settings › Appearance › Layout › Home Screen lets you choose which rows Home shows and their order.
- On TV, the Up Next card can be answered with the remote: OK plays the next episode.

### Privacy
- **Playlist details sealed on the device:** each playlist's link, username, backup links and guide link are sealed together with the same device key as its password, and the plain copies are wiped from the app's storage on the first launch after updating. If this device's key is ever reset, the playlist stays listed and asks you to sign in again.
- **Software keys on some devices:** on some Fire TV devices without a hardware key store, the key is kept in software. It still can't be copied out by apps, but it's less protected on a rooted device.
- **Rolling back:** 0.2.0 can't be rolled back to an earlier version without uninstalling it and adding your playlists again.

## v0.1.9: Choose your categories, and Recently Added Series (19 November 2026)
You can now choose which categories show, one at a time or a whole region at once, and Home has a row of new series.

### In short
- Categories that start with a region, such as "EU|", now take their country and language from their name, so Show Content In leaves out the ones you don't watch.
- Settings › Playlists › Manage Categories lets you set a category's country, hide or show a single category, or hide a whole region, including categories your provider adds to it later.
- A new setting, Hide Categories Without a Country, also hides region categories such as "EU| Mixed" that don't say which country they're for.
- Home has a new Recently Added Series row after Recently Added Films.
- On TV, a new Show Content In choice now updates your lists straight away, and the signing-in screen no longer jumps when the app opens.

### Categories
- **Countries from category names:** a category under a region prefix such as "EU|", or with no prefix, takes its country from the words in its name (English or the country's own name), and that country decides its language and the heading it sits under. Regions such as EU no longer count as English.
- **More region playlists read right:** countries with no prefix code of their own ("EU | Malta", "EU | Cyprus", "EU | Georgia"), short and native forms ("EU | Czech Cinema", "EU | Turk Spor"), a second region's tag ("EU | EXYU General", "EU | Scandinave"), and the name after a provider's own tag ("24/7 | Turkey", "24/7 | Arabe", "VIP | Latin Sport") now say their language, so Show Content In hides them too. "EU | UK General" goes under United Kingdom. A category whose name says nothing about its language is still shown; set its country or hide it in Manage Categories.
- **Hide Categories Without a Country:** a new setting in Playlists › Languages, off by default. While Show Content In leaves languages out, it also hides region categories that don't name a country.
- **Manage Categories:** set any category's country (Automatic, No Country or a country), hide or show one category, or use Hide All / Show All for a whole region. A category can be shown on its own while the rest of its region stays hidden. Choices are kept for each playlist and when it refreshes. On TV everything works with the remote.
- **Reset Category Choices:** it now also undoes hidden categories and chosen countries and regions, and it keeps your Show Content In choice.

### Home
- **Recently Added Series:** the newest series, by the same rules as Recently Added Films, with See All. On phones and tablets you can move it or switch it off in Settings › Appearance › Home Screen.

### Fixes
- **Show Content In on TV:** choosing new languages now refreshes your lists straight away; before, the choice was saved but nothing changed until the next refresh.
- **Signing in on TV:** the logo stays exactly where it is when the app opens, with "Signing in…" and Cancel centred together under it, so the screen no longer jumps and Cancel never covers the credit at the foot.
- **Home on phones:** no dark band appears behind the search, settings and menu buttons as you scroll; they float over the page, and what scrolls under them and the status bar fades out softly instead of clashing with them.

## v0.1.8: A new look on TV, and new film, series and guide pages on phones (18 November 2026)
Fire TV, Android TV and Google TV get the new design phones got in 0.1.7, and phones and tablets get a page of their own for every film and series.

### In short
- On TV, the menu on the left is now a slim column of icons that opens with page names when you press Left, so every page has more room.
- TV Home opens with the newest films filling the screen, and Live TV shows what's on now and next on every channel, with a preview beside the list.
- On phones and tablets, every film and series has its own page with its details, cast and More Like This; series list their seasons and episodes.
- The TV Guide, Movies and Series pages on phones and tablets are redesigned.
- Fire TV: in-app updates work again on Fire OS 7. If this update fails on your Fire TV, download it once from elbeehq.com/apk with a browser or a file-transfer app; later updates will then install from the app.

### TV
- **Warmer colours:** pages, panels and guide cells use warm near-black shades instead of flat grey. The amber highlight on whatever you've selected is unchanged.
- **A slimmer menu:** the menu down the left is now a column of icons laid over the page. Press Left to open it with the page names and the playlist you're using. It opens on the page you're on, and Settings opens at the top.
- **A new Home:** the newest films fill the screen with Play, Favourite and More Info, followed by Continue Watching, On Now and the rest of Home's rows.
- **A new Live TV:** the category you're in and the ones next to it sit as buttons along the top; the first opens the full list (Back closes it). Each channel shows its logo, number, name, what's on and how far through it is, and the selected channel also shows what's next. A preview beside the list follows the channel you're on, with its colours softly behind it.
- **A smaller player bar:** the controls sit in a slimmer bar along the bottom, so more of the picture shows, with Play/Pause in the middle.
- **Film and series pages:** the poster's colours softly light the page.
- **More Like This:** the row of similar titles under a film or series is now called More Like This, as on phones (it was Related).

### Phones and tablets
- **A new TV Guide:** pick a day from the buttons along the top. A line marks the current time, and Now brings it back into view.
- **New Movies and Series pages:** a carousel of new titles at the top, then Recently Added and a row for each category, each with See All. The category buttons open the full list.
- **A page for every film:** year, length, genre and age rating, a description you can expand, director and cast, then Play or Resume, Start from Beginning, Favourite, Subtitles & Audio and More Like This.
- **A page for every series:** its seasons and episodes, with what you've already watched, Next Episode and More Like This.
- **No repeated categories:** a category your provider lists once per country now shows as a single button.

### Fixes
- **Updates on Fire TV:** in-app updates now install on Fire TV devices with Fire OS 7; before, they stopped with "The download isn't a readable app package". A device on 0.1.7 or earlier needs 0.1.8 installed by hand once (elbeehq.com/apk); updates after that work from the app.
- **Long titles on Home:** a title too long for two lines now ends with "…" below the playlist name instead of running underneath it, and the banner grows to fit.

### Accessibility
- **TalkBack on TV:** the menu's icons and the Continue Watching cards now read their names.
- **Settings choices:** each choice is a single stop that TalkBack reads with whether it's selected.

## v0.1.7: A new look on phones and tablets (18 November 2026)
Phones and tablets get a completely new design: warmer colours or a Light look, a Home full of things to watch, clearer Live TV, a new player page and tidier Settings.

### In short
- A warmer dark design throughout, and a Light look if you prefer it (Settings › Appearance › Appearance).
- Home now has rows for Continue Watching, On Now, Recently Added Films, your favourites and recommendations. You choose which rows show, and in what order.
- Live TV shows each channel's programme times, how far through it is and what's on next.
- The player opens full screen with the title, its details and the controls laid out clearly; swipe down to keep it playing while you browse.
- Channel and film names are tidier: provider codes such as "EN|" are hidden.
- Settings is reorganised the Android way, with one page per area.

### Look
- **Warmer dark, or Light:** pages, cards and bars use warm near-black shades instead of flat grey. Settings › Appearance › Appearance chooses Dark, Light or Automatic (follows your device).
- **Colour from the picture:** behind the player and Home's banner, the picture's own colours softly light the page. Play buttons and badges keep the honey-to-ember colours; everything else is quieter.

### Home
- **A banner of new films:** the newest films fill the top of Home, with Play, Favourite and More About.
- **Rows to choose from:** Continue Watching, On Now, Recently Added Films, Favourite Channels, Recommended for You, Because You Watched, Favourite Movies and Favourite Series. A row only shows when it has something in it, and See All opens the full page.
- **Your rows, your order:** Settings › Appearance › Home Screen turns each row on or off and changes their order.
- **Which playlist:** the playlist you're using is named at the top left; if you have more than one, tap it to switch.

### Live TV
- **More in each row:** each channel shows its logo, number, name, what's on with its times, how far through it is, and what's next. The channel playing sits on a card of its own.
- **Categories along the top:** the category you're in and the ones next to it are buttons along the top; the button with arrows opens the full list.
- **One row per channel:** when your provider lists several versions of the same channel (for example in different qualities), they now share one row marked "2 feeds" (or however many).

### Player
- **Full screen, and out of the way:** the player now opens over the whole screen. The arrow at the top left, or a swipe down, takes you back to the page with the small player still going.
- **Films and episodes:** the title and its details come first, then the timeline, Play/Pause between bigger skip buttons, Favourite, Start Over and Subtitles & Audio, then the description, the cast and More Like This.
- **Live channels:** the channel, what's on with how long is left, Favourite, Channels and Subtitles & Audio, then what's on later and the channel list.

### Names
- **Tidier names:** codes such as "EN|" and provider tags are hidden by default, and quality words become a small badge. This applies in lists, the player and the notification.
- **No decorative rows:** heading rows in a provider's channel list (such as "★★★ News ★★★") no longer show up as channels.

### Settings
- **Laid out the Android way:** Settings opens with your playlist and one row for each area, each with its own icon. About and Reset have pages of their own, and every reset is in red.
- **Back:** on a phone, Back goes up one level in Settings.
- **All languages again:** Show Content In can be set back to All Languages.
- **Channel order kept:** with Show Content In set to some languages, All Channels keeps your provider's order instead of mixing categories together.
- **Search shows where:** search results say where a setting is ("Settings › Playback › Audio").

### Accessibility
- **TalkBack:** every new button and row has a spoken name, and a switch row is one stop that says whether it's on or off.

### TV
- **Sign-in:** after you try to sign in, the remote's selection goes back to the form.

## v0.1.6: Playlists that can't open, and playlist names (18 November 2026)
A playlist whose subscription has ended no longer leaves the app stuck at launch: it tells you why and lets you pick another. Every playlist can now have a name of your choosing.

### In short
- If a playlist's subscription has ended, or the provider has turned the account off, the app tells you at launch (with the end date) instead of waiting forever on the loading screen.
- A load that stalls now stops with a clear message and Try Again, instead of never finishing.
- You can name each playlist, and the app shows which one is open.
- Cancel now works on every load, not only the first.

### Playlists
- **Ended or turned-off accounts:** ElBee Player checks the account before loading anything. If the subscription has ended, the provider has turned the account off or the sign-in is refused, it shows Choose a Playlist with the reason ("This playlist's subscription ended on 12 November 2026.") and Try Again, Edit…, Remove… and Add Playlist…. It checks at launch, when you switch playlist, when you add one and when you refresh.
- **No more endless loading:** signing in, opening the saved library and downloading the playlist each have a time limit. A server that stops sending, or never answers, now ends with a clear message and the same choices.
- **M3U links that don't work:** a link that's refused, gone or empty is reported the same way before anything loads.
- **Name your playlists:** a name field when you add or edit a playlist (it starts as the server's address). Edit… is on every playlist in Settings › Playlists and in Choose a Playlist.

### Loading
- **Cancel on every load:** opening a playlist at launch, switching to another and reloading one after an edit now offer Cancel too. Cancel takes you to Choose a Playlist.
- **Refresh shows progress:** Refresh Playlist & Guide Now shows how far it has got, in Settings › Playlists.

### Accessibility
- **Which playlist:** with TalkBack, a playlist's buttons say which playlist they act on ("Edit, Living Room").
- **Why it couldn't be added:** the reason a playlist couldn't be added is read out, and on a phone the page scrolls to it.

### TV
- **Which playlist:** "Playlist: <name>" sits in a quiet line at the top of every page.

### Phones and tablets
- **Which playlist:** the open playlist's name shows at the top of Home, in Choose a Playlist and in Settings.
- **No refresh pop-up:** the "Refreshing…" message that popped up over the page is gone; the loading strip already shows it.

## v0.1.5: Stopping playback fixed (17 November 2026)
Stopping or changing what's playing no longer closes the app when your playlist's addresses start with https.

### In short
- Fixes the app closing when you stopped a channel or station, changed channel or left the Radio page, if your playlist uses secure (https) addresses.

### Fixes
- **Stopping and switching:** pressing Back on a station or channel, leaving the Radio page, changing channel, closing the small player and moving between a film and a channel no longer close the app when your playlist uses secure (https) addresses.

## v0.1.4: Loading and format badges (17 November 2026)
Every load now shows how far it has got, posters say what format a title comes in, and an update download that stalls tells you why.

### In short
- Every load now shows its steps and a bar that fills steadily: at launch, when you switch playlist and when you refresh, not only the first time.
- Posters and title pages show the picture and sound format a film or series comes in.
- If an update download stops, the app says why and offers Try Again.

### Loading
- **Progress on every load:** first launch, later launches, switching playlist and Refresh Now each show the steps in order, with a bar that fills and never goes backwards. A load that's over in under a second shows only the logo.
- **Updates while you browse:** when a library you're already using updates, it shows in a thin strip on the page instead of covering it.

### Posters and title pages
- **Format badges:** films and series show their picture and sound format, as on the Mac.

### Updates
- **Stalled downloads explained:** an update download that stops says why ("No internet connection.", "The update server isn't answering." or "The download stopped.") and offers Try Again.

## v0.1.3: Spatial Audio (17 November 2026)
Films and channels with surround sound can now go to your TV or soundbar as they are, and the player tells you what it's sending.

### In short
- Surround sound now goes straight to your TV or soundbar when they can play it. It's on by default (Settings › Playback › Audio › Spatial Audio).
- The player shows "Spatial Audio" or "Surround 5.1" while that's what is reaching your TV or soundbar.

### Playback
- **Spatial Audio:** a new setting in Playback › Audio, on by default. Surround sound goes straight to your TV or soundbar when they can play it. If they can't take the spatial version, ElBee Player sends the same sound as ordinary surround; if they can't take surround either, the device plays the sound itself, as before. Turn it off to always send ordinary surround (5.1).

### Player
- **What you're hearing:** the player's info line says "Spatial Audio" or "Surround 5.1" while that's what reaches your TV or soundbar, and nothing for ordinary sound.

## v0.1.2: ElBeeHQ credits (16 November 2026)
A small release: ElBee Player now says who makes it, and About lists the trademarks it mentions.

### In short
- The start screen and About now show that ElBee Player is made by ElBeeHQ.
- Third-Party Notices lists the trademarks of the platforms the app runs on.

### TV
- **Start and loading screens:** a quiet "from ElBeeHQ" at the foot of the screen. The ElBee Player logo and name stay where they were.

### About
- **Made by ElBeeHQ:** the ElBeeHQ logo ends the About page on TV, and the General tab on phones and tablets.
- **Third-Party Notices:** now lists the trademarks of the platforms ElBee Player runs on, and the font the ElBeeHQ logo is drawn from.

## v0.1.1: Fire TV fixes (15 November 2026)
Fixes from the first weeks on Fire TV: paste your whole provider link to sign in, loading that ticks off in order, a TV Guide that keeps its full width, and a clearer Manage Playlists.

### In short
- Sign in by pasting the whole link from your provider; the app fills in the server, username and password for you.
- Loading shows Live TV, Movies and Series ticking off one by one.
- On TV, the TV Guide keeps its full width with the small player in the corner, opens at the current time, and Left and Back get you to the menu more easily.
- Manage Playlists is clearer: each playlist is a card with its own buttons, and Refresh tells you when it last ran and what it found.

### Sign-in
- **Sign in from a link:** Fill In From Link opens a box where you can paste or type the whole link from your provider, then fills in the server, username and password. Paste From Clipboard is still there too.

### Loading
- **Loading in order:** Live TV, Movies and Series each tick off in turn. The TV Guide row says it carries on loading in the background. Cancel disappears once loading is done.
- **A steadier start screen:** a larger logo with the ElBee Player name in the middle of the screen, which stays put from launch to the loading screen. On TV the loading steps sit in one row.

### TV
- **TV Guide keeps its full width:** with the small player showing, the guide no longer narrows; the small player sits in the top-right corner beside the programme's details.
- **TV Guide clock:** shows the day and date with the time, in your device's language and 12- or 24-hour setting.
- **TV Guide opens at now:** each time you open it, it starts at the current time with the now line on screen. Back from full screen still returns you to the programme you were on.
- **Easier way back to the menu:** in the TV Guide, Left goes back through programmes only as far as the one on now (further only where the channel has catch-up), then to the channel names, then the menu. Back goes straight to the menu.

### Settings
- **A clearer Manage Playlists:** each playlist is a card with its own buttons: Make Active, Refresh Playlist & Guide Now and Remove…. Add Playlist… has its own button. On TV, next to the small player, the buttons wrap onto a second line instead of squeezing.
- **Refresh tells you what happened:** Refresh Playlist & Guide Now shows that it's working, then says when the playlist was last refreshed and what it found. If your provider can't be reached, it says so and your lists stay as they were.

### About
- **Third-Party Notices:** now lists Okio, and each build lists only what it contains.

## v0.1.0: First release (14 November 2026)
The first public release of ElBee Player for Android: one app for TV and phone that plays the playlist you already have from your TV provider.

### In short
ElBee Player is a media player. It includes no channels, films or other content. Use your own playlist from your TV provider.

- Live TV, TV Guide, Catch-Up, Radio, Movies, Series, Favourites, History
- Server Sign-In or M3U playlist
- TV remote and touch layouts
- Built-in updates

Coming next: easier playlist management, pasting a whole link, smoother loading.

### Pages
- **Home and Recently Added:** what's new in your library and what to pick up next.
- **Live TV and TV Guide:** your channels and a full guide, with a small player that stays with you while you browse.
- **Catch-Up:** where your provider offers it.
- **Radio, Movies and Series:** your library, organised into clear pages with posters and categories.
- **Favourites and History:** keep what you like and pick up where you left off.

### Sign-in
- **Server Sign-In:** the server address, username and password your provider gave you.
- **M3U playlist:** add a playlist link, with an optional guide link.
- **Private:** sign-in details are stored encrypted on your device (Android Keystore). No accounts, no advertising, no analytics.

### One app for every screen
- **TV remote layout:** a menu down the side, large text, and everything reachable with the remote's arrow buttons. Fire TV, Android TV and Google TV.
- **Touch layout:** tabs on phones, a side menu on tablets, portrait and landscape.
- **Player:** full screen, with audio and subtitle choices.

### Updates
- **Built-in updates:** the app checks a signed list of releases when it opens (at most once a day) and from Settings › General › Updates. It shows what's new and asks before it installs. It never downloads on a metered connection without asking.

### Coming next
- **Manage Playlists:** a clearer screen for adding, editing and removing playlists.
- **Fill in from link:** a box where you can paste the whole link, so a link copied on your phone can be used on your TV.
- **Loading:** every step of the first load shown and ticked off in order, and a smoother hand-over between the two start screens.
- **TV Guide with the small player:** the guide uses the full width where the small player isn't in the way.

---
ElBee Player is a media player. It includes no channels, films or other content. Use your own playlist from your TV provider.
