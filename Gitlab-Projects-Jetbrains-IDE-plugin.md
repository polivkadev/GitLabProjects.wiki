This plugin is adding GitLab support to your favorite Jetbrains IDE.

# Settings
To set the plugin up you need to add info about your gitlab server and token with access to the api.
## Settings Dialog

To open settings dialog go to

File -> Settings -> Version Control -> GitLab

--settings.png

Click Add New GitLab Server

--addServer.png

Add info about your server.

Example:
- UI Server: https://gitlab.com/ (needs to be with correct protocol)
- Repo Server: gitlab.com (fill this if your UI is running on different URL than your repos are checkout from, otherwise leave empty)
- Acess Token: You gitlab access token (needs REST API access)
- Checkout method, if you prefer to checkout projects over SSH or HTTPS
- Default remove branch on merge: should the branch be deleted when merged via code review tool
# Sharing a project
This plugin allows you to share your new projects into your GitLab instance.

Use

VCS -> Import into version control -> Share on Gitlab

--share.png

Add info about your project.

# Cloning a project
It also provides an autocompleter for your gilab projects into IDE git checkout dialog. 

Do

VCS -> Checkout from Version Control -> Git

Start typing and it dialog will offer you list of your GitLab projects.

--clone.png

# Merge requests
## Creating merge request
## Listing merge requests