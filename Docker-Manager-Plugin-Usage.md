The Docker Manager plugin provides easy one-click upgrades for your Discourse instance.

## Usage
As an admin, visit `/admin/docker`. It should look like this:

<!-- ![image](https://f.cloud.github.com/assets/627891/2485738/04aa7460-b11d-11e3-86b0-339c491dd40c.png) -->
![image](https://f.cloud.github.com/assets/627891/2485744/24c8e420-b11d-11e3-946b-bc4709852d2a.png)

Looking at the page, you have:

 - Discourse version and upgrade button
 - List of plugins and upgrade buttons
 - Process list
 - Upgrade log (not shown)

If the upgrade buttons do not appear, try refreshing.

### Performing an upgrade
To perform an upgrade, click on the upgrade button and scroll down to the Log. A log of the upgrade should appear, autoupdated as it happens. The last lines will be "Killing sidekiq" and "Restarting unicorn".