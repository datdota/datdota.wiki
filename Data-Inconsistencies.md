What are some of the main reasons why there could be a difference between the data shown on datdota, and reality? And, where possible, how can we fix this? First let's look at a rough data functionality timeline:

![](https://raw.githubusercontent.com/datdota/datdota/master/images/functionality_timeline.png)

### Valve modified/deleted some data in the WebAPI

Historically Valve have deleted some teams out of the WebAPI. If you look at historic matches involving teams like Ad Finem in the WebAPI, you'll notice that radiant_team_id or dire_team_id (where appropriate) are missing - along with the relevant name and logo.

In one other significant case, Virtus Pro Polar, Valve have retroactively merged VPP into the main Virtus Pro team account, meaning that in cases where VPP vs VP occured (such as #1053890714) to have only a single (team, match) reference.

Both of these issues can be rectified using replay parsing - the Dota 2 team IDs are encoded directly into the replay. For Source2 replays, this has already been done.

### Teams have changed some information

NoTidehunter was renamed into Alliance, Tongfu was renamed to Newbee Boss. In many cases, these deviations are quite well known. A 5-man roster changing organization can either rename, or take the existing internal team ID ($5JuNGz$ for example left that their team and joined the (existing) Team Liquid team).

This would mostly require a combination of replay parsing and human input to establish when these changes occurred.

### Players play official games on smurf or borrowed accounts

In the case of unshared borrowed accounts, we mostly mitigate this by having a well maintained smurf list - merging data as it's being streamed in.

When users share a smurf (for example MiSeRy used EternaLEnVy's smurf at ESL One Genting 2018), manual intervention is required.

### WebAPI incorrect data

Sometimes the WebAPI is totally wrong.

![](https://raw.githubusercontent.com/datdota/datdota/master/images/broken_last_hits.png)

In the above snippet, it shows Illidan getting 2000 last hits (at the time, the record). In fact he actually got 2063 last hits - but the WebAPI limited the output. These cases are rare, and almost always require a human to observe them (anomaly detection would likely be too difficult, or be too much work) and write code to detect & fix them.