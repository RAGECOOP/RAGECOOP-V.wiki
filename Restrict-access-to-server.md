It's not possible to add a server password, although if you want to announce the server (AnnounceSelf) but want to restrict access, you can use the [Management resource](https://github.com/RAGECOOP/GTAV-RESOURCES/tree/main/Resources/RageCoop/RageCoop.Resources.Management#readme).

- Download `RageCoop.Resources.Management.respkg` from https://github.com/RAGECOOP/GTAV-RESOURCES/releases/tag/nightly and put it in the folder `Resources\Packages`
- Run the server, the following commands must be executed in the server console
- `/register username password` (replace `username` by your user name and `password` by your password)
- `/setrole username Admin` (replace `username` by your user name)
- `/unregister Sausage` (it's the default Admin user)
- Press `Ctrl + C` to stop the server
- Edit `Config.json` in `Resources\Server\data\RageCoop.Resources.Management` and change `AllowGuest` to `false`.
- Run the server again

Now only registered users (with `/register` command) can join the server, they must type the password in RageCoop menu.

Commands can also be executed in the game chat.