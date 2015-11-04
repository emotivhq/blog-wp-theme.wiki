You'd be surprised at how much better this clunky-ass process is than FTP or the alternatives. Git on Siteground and Codio is a no go. So here's what you have for now, to GyShiDo until Rackspace comes through:

1. Spin up Codio project using certified LAMP stack
2. Run `$ git clone git@github.com:giftstarter/blog-wp-theme.git`
3. Run `$ npm install -g grunt-cli`
4. Run `$ npm install`

Alternatively, you can clone https://codio.com/thinq4yourself/GiftStarter-Blog-Theme

5. `$ git remote add github git@github.com:giftstarter/blog-wp-theme.git`
6. * Do some changes. Double check 'em!
7. Git `add` and then `commit` changes
8. `$ grunt beep`
9. Go to https://github.com/giftstarter/blog-wp-theme/releases
10. Download the latest release `.zip` file (ie - `0.0.2`)
11. Go to WP Network Theme installer: http://blog.giftstarter.com/wp-admin/network/theme-install.php?upload
12. Upload the recently downloaded, versioned theme package to the WP Network
13. Remove the old one from here: http://blog.giftstarter.com/wp-admin/network/themes.php (ie - `Version 0.0.1`)
14. Go to the site Theme manager: http://blog.giftstarter.com/wp-admin/themes.php
15. Activate the recently added/upgraded theme

> **NOTE:** You won't be able to run locally, since this repo is the theme only. You have to be ninja at your changes, and be patient to wait to see your changes live until after releasing it. Develop locally, upload theme, test it out. Once the heavy lifting is done, you can start to add style changes via Wordpress plugin. Just install one or use the `Customizer`.