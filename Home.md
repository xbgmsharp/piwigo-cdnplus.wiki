# piwigo-cdnplus

This place is mean to store the documentation of the plugin [piwigo-cdnplus](http://piwigo.org/ext/extension_view.php?eid=788).

Feel free to edit it and contribute.

This [plugin](http://piwigo.org/ext/extension_view.php?eid=788) allow easy Content Delivery Network (CDN) integration on your web gallery [Piwigo](http://piwigo.org).

Incorporating a CDN with your website gives you several benefits, including the following:
 * Faster Page Loads - Since most of your files will be served from a much closer location to your end-users, the speed in which your page loads will be greatly increased.
 * Reduced Server Load - Since most of your files are no longer served by your own host, your server will be freed up to perform the basic tasks required of it.
 * Handle More Visitors - Because of the improvements just mentioned and other factors, your website will be able to handle the strain of a much larger user base that it could otherwise.
 * Higher SEO Rankings - Caused by the increase in performance to your site, something Google recently claimed effects SEO rankings.

You can read more about CDN on the [CDN Wikipedia page](https://en.wikipedia.org/wiki/Content_delivery_network) and [use this link](http://www.cdnplanet.com/) to help you select the right CDN.

Here are some popular CDN providers that will work with CDN for Piwigo!
 * [EdgeCast Networks](http://www.edgecast.com/)
 * MaxCDN
 * CDNify
 * Amazon CloudFront
 * CDN77
 * CDNetworks
 * CacheFly
 * KeyCDN

## Admin panel
CDNPlus does not provide any CDN service. It provide only a integration with CDN.

![Sample Admin panel](https://github.com/xbgmsharp/piwigo-cdnplus/wiki/Piwigo_CDNPlus_Admin_panel.png)

**Enabled CDN**: You first need to enable the plugin before configuring your host.

**Multiple CDN roots**: If you want to use multiple CDN host, you need to check the box.

**Site Root**, should remain unchanged to ``/``, unless you want only a part of your gallery to be serve by a CDN. **Not implemented yet**

**CDN Domain**: Insert the CDN host you wish to use.

**Keep HTTPS in urls**: If you gallery is serve via HTTPS and your CDN support HTTPS, then activate this option.

**Apply to theme**: Will rewrite the theme resources to the CDN host, it will modify the ``*.js`` and ``*.css`` files. The specify host will be use to serve the ``*.js`` and ``*.css`` files.

**File Types**: Select the file extension you want a specific host to use.
For example ``*.jpg`` use ``cdn1.mydomain.com`` and ``*.png`` use ``cdn2.mydomain.com`` and ``*.mp4`` use ``cdn3.mydomain.com``.

**Extra Filetypes**: If for what ever reason your file type is not list, you can always had some manually as follow ``png,jpg``.

The file types list is generated dynamically base on the supported file type supported by your activated plugins and the web gallery.

**Ignore Files**: Use this if you want to ignore a specific path or file of your gallery. **Not implemented yet**

## Translation
You can help by translating the plugin in your language. Thanks to the contributors.
It is available via the [translate tool](http://piwigo.org/translate/project.php?project=cdnplus) from piwigo.

## Support
To get support, please create new [issue](https://github.com/xbgmsharp/piwigo-cdnplus/issues)

Help me improve the plugin, rate my [plugin](http://piwigo.org/ext/extension_view.php?eid=788), and if possible please send a greeting message to me ;)