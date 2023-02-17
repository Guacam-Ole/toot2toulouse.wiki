The Service application does all the heavy work like collecting toots and sending them to twitter and should be called without paramters using a cronjon. (see readme). The following additional operations can be done by the service (`dotnet Toot2TouloseService.dll [parameter(s)]`

|command|parameter(s)|description|
|-|-|-|
|upgrade|[version?]|Upgrades the database to the mentioned [version]. If version is missing to the most current version. Call this if you install a new version but have a database running at a previous version.
|version||Display application version|
|search|[user]@[instance] [query]|search for a query from the user; The number of matches might be limited by the instance config|
|invite|[user]@[instance]|sents an invite to that user.|
|listids||List all Ids and corresponding Usernames as well as any block that might be set|
|single|[userid] [tootid]|sends a single toot. Is meant for admin-tests and NOT for regular users as updates will not be saved|
|block|[userid]|block a single user|
|unblock|[userid]|remove block from a single user|
|🔮stats||collect and store statistics|
|🔮ping||ping other instances about your existence|
|🔮cleanup||remove inactive users (blocked by auth error) (Intervals.AuthFailureDeleteDays)|