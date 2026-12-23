=== Lightbox with PhotoSwipe ===

Contributors: awelzel
Tags: lightbox, photoswipe, attachments, images, gallery
Requires at least: 6.5
Tested up to: 7.2
Stable tag: 5.25.4
Donate link: https://paypal.me/ArnoWelzel
License: GPLv2
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Integration of PhotoSwipe (http://photoswipe.com) for WordPress.

== Description ==

This plugin integrates PhotoSwipe to WordPress. All linked images in a post or page will be displayed using PhotoSwipe, regardless if they are part of a gallery or single images.

More about the original version of PhotoSwipe see here: [http://photoswipe.com](http://photoswipe.com)

You can also display EXIF data from supported image types.

As of version 4.0.0 this plugin requires at least WordPress 5.3 and PHP 7.0. Older PHP version will cause problems. In this case you have to upgrade your PHP version or ask your hoster to do so. Please note that WordPress itself also recommends at least PHP 7.4 - see [https://wordpress.org/about/requirements/](https://wordpress.org/about/requirements/).

Please keep in mind: not the visible thumbnail is relevant, but only the image link. Images should always be linked to the file and not to the attachment page. Since version 5.6.1 there is an option to fix attachment links which can be enabled if needed - however this may slow down your website since then all links on a page will be checked if they are attachment links.

== Installation ==

1. Extract the contents of the package to the `/wp-content/plugins/lightbox-photoswipe` directory
2. Activate the plugin through the 'Plugins' menu in WordPress

== Frequently Asked Questions ==

= Why was PhotoSwipe 4 removed? =

PhotoSwipe 4 has been "end of life" for a long time and contains a number of issues with some devices which can not be fixed. Also the sharing options did not work properly any longer and also had security issues.

Please do not downgrade to older versions which include PhotoSwipe 4! This will put your website to risk! There are known security issues with PhotoSwipe 4!

= Issues with "optimizing" plugins =

The plugin uses JavaScript modules for PhotoSwipe 5. This will not work, if you use any kind of "JavaScript optimizing" with a WordPress plugin which combines all frontend scripts into one single file. Make sure that Lightbox with PhotoSwipe is excluded from any kind of "optimization", otherwise the plugin may not work.

= Using the plugin =

All linked images in a post or page will be displayed using PhotoSwipe, regardless if they are part of a gallery or single images.

Make sure that you link the image or gallery directly to the media and not the attachment page (in galleries the option `link=file` should be set).

If you want to display an image in it's own lightbox which does not display other images from the same post or page, you can add the attribute `data-lbwps-gid` to the link element with a unique value for this image. This value must not be a number since numbers are already used internally. For example you could the file name of the image like this:

`<a href="myimage.jpg" data-lbwps-gid="myimage.jpg"><img src="myimage-300x300.jpg" alt="My Image" /></a>`

You can also add the same `data-lbwps-gid` attribute to multiple single images to combine them in the same lightbox.

Note: the parameter was renamed from `data-gallery-id` to `data-lbwps-gid` in version 2.97 to avoid conflicts with existing themes or plugins!

Starting with release 3.1.14 this is also supported for Elementor image widgets and Elementor image carousel widgets.

= How to disable the plugin in certain pages/posts =

Please note: the order of the parameters have changed in version 1.90.

Some other plugins use PhotoSwipe as well and it may be neccessary to disable Lightbox with PhotoSwipe on some pages or posts - for example on the product pages of WooCommerce.

You can either configure the pages/posts manually in the settings or you can use the filter `lbwps_enabled`. This filter gets the ID of the current page/post and if the lightbox is currently enabled (`true` or `false`). If the filter returns `true`, the lightbox will be used, if it returns `false` the lightbox will be disabled - which means, no scripts and stylesheets will be included at all on the current page/post.

Example:

`
// Disable Lightbox with PhotoSwipe on WooCommerce product pages

function my_lbwps_enabled($enabled, $id)
{
    if (function_exists('is_product')) {
        if (is_product()) return false;
    }

    return $enabled;
}

add_filter('lbwps_enabled', 'my_lbwps_enabled', 10, 2);
`

= How to modify the caption =

The individual parts of the caption can be modified using the following filters. Each filter gets the ID of the current page/post and the original text to be used. You can either return the text as it is or modify it if needed.

`
lbwps_caption_caption
lbwps_caption_title
lbwps_caption_description
lbwps_caption_filename
lbwps_caption_exif
`

Example:

`
// Add copyright notice to caption title

function my_lbwps_caption_title($title, $id)
{
    return sprintf('%s<br>Copyright (c) %s Foobar', $title, date('Y'));
}

add_filter('lbwps_caption_title', 'my_lbwps_caption_title', 10, 2);
`

= How to style the caption =

Please use the web developer tools of your browser to examine the caption elements in an opened lightbox view and to learn which CSS classes are used.

= Why is there no "zoom animation" when opening the lightbox? =

PhotoSwipe has the option to create a zoom animation from the thumbnail to the final image when opening the lightbox. However, this does not work well with square thumbnails since the thumbnail is just enlarged to the final image size without keeping its aspect ratio. This would result in a quite weird image display where a square thumbnail gets stretched to a portrait or landscape image before the final image is loaded. Just having a fade-in animation is the better solution.

= Conflict with PublishPress Blocks (Advanced Gutenberg Blocks) =

Lightbox with PhotoSwipe works fine with Gutenberg gallery blocks as well. However when you use the "PublishPress Blocks" plugin it brings its own lightbox script which can cause conflicts. To avoid any problems, you should disable the Advanced Gutenberg lightbox in the settings. Disable the option "Open galleries in lightbox" in the backend configuration of PublishPress Blocks.

= How to change the order of the images in the lightbox? =

If you want to display the images not in the order in which they are in the source code you can use the attribute `tabindex` in the image links. Also see [https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex) on how to use this attribute.

= Why are my SVG images not displayed properly in the lightbox or not displayed at all? =

SVG is a vector based format and SVG images can be displayed at any size. However PhotoSwipe needs to know the size of an image to be able to display it in the lightbox.

Lightbox with PhotoSwipe tries to determine the size based on the width/height attribute of the root element in the SVG structure. If these attributes are not available, the viewbox is used. If none of these values are present, the SVG can not be displayed in the lightbox.

Reading SVG files also requires the SimpleXML extension for PHP to be available. Without this extension SVG files can not be displayed at all.

= Licensing =

To avoid any confusion: this plugin was published with the agreement of Dmytro Semenov.

= Source and contributing =

If you change any of the stylesheets or frontend scripts in the `assets` folder you need to run `make build` to generate new compressed frontend assets.

The main repository for the source code can be found at [https://codeberg.org/askaaron/lightbox-photoswipe](https://codeberg.org/askaaron/lightbox-photoswipe).

== Screenshots ==

1. Example for the use in the frontend
2. General options in the backend
3. Theme options in the backend
4. Options for captions in the backend
5. Desktop options in the backend

== Changelog ==

= 5.25.4 =

* Fixed a vulnerability which allowed to inject frontend code using specially crafted comments.

= 5.25.3 =

* Revert changes from 5.25.2, since they introduced a new issue. If you need to workaround problems with WooCommerce, please add your own custom CSS for this.

= 5.25.2 =

* Added more specific selector for the image element in the lightbox to avoid issues with WooCommerce.

= 5.25.1 =

* Updated WordPress compatibility information.

= 5.25.0 =

* Fixed incorrect cleanup of static transients for non-default database table prefixes (for example in multisite installations).

= 5.24.0 =

* Set custom user agent when requesting remote images to avoid errors when servers expect certain user agents.
* Check remote image URLs if the URL is available at all and if the reported content type indicates an image.

= 5.23.0 =

* Enable "drag to close" and "pinch to close" for mobile devices.

= 5.22.0 =

* Refactoring of caption sanitizing avoid errors opening PhotoSwipe in case DOMPurify throws an exception.

= 5.21.0 =

* Fixed a backend warning caused by the removal of PhotoSwipe 4 and the options for it.

= 5.20.0 =

* Transients for metadata of local images are stored with an expiration date again to avoid bloat in the database.

= 5.19.0 =

* Properly handle URL-encoded special characters, such as German umlauts, in the file name (thanks to Felix Edelmann).
* Implemented DOMPurify to properly sanitize caption output in the frontend.
* Removed PhotoSwipe 4 since this version is long end of life and not safe to use any longer.

= 5.18.0 =

* Fixed vulnerability which allowed frontend code injection using image attributes (thanks to Nguyen Huy Tien for reporting this).

= 5.17.0 =

* Add check for missing image size and correct version info.

(for older changes please see the changelog in the source repository)
