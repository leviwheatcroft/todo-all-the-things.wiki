Right now only dropbox is supported. [Nextcloud is planned](https://github.com/leviwheatcroft/todo-all-the-things/issues/1).

## Dropbox

You need an API key for dropbox storage to work. You don't need 1 key per user, only 1 key for each group of users accessing the same lists.

Go to [Dropbox > Create an app](https://www.dropbox.com/developers/apps?_tk=pilot_lp&_ad=topbar4&_camp=myapps)

1. Choose an API:
Choose "Dropbox API", you don't need business team info.

2. Choose the type of access you need:
Choose "App folder"

3. Name your app
This must be unique amongst all dropbox apps, so "todo" won't work, maybe "company-name-todo"?

4. Choose the Dropbox account that will own your app
You might only have 1 account?

Finally, on the next page you need to "generate an access token". You won't be able to view the generated token again later so save a copy of it.