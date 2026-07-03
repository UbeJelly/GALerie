<p align="center">
    <img src="Assets/GALerie_icon.png"><br>
    Lite, fast anime girls x programming books gallery<br>
</p>

<h1>GALerie</h1>

Fetches images of anime girls holding programming books from https://github.com/cat-milk/Anime-Girls-Holding-Programming-Books thru Github REST API.

<p align="center">
    <img src=".github/img/browse_screenshot.png" alt="Screenshot of Browse section where it lists programming book buttons and shows images of anime girls with programming books in grid gallery arrangement.">
</p>

## Usage

You can click on a thumbnail to save the image at `~/Documents/GALerie/Anime_Girls`, and click on any languages to load its images. This project requests from the [original repository](https://github.com/cat-milk/Anime-Girls-Holding-Programming-Books) by default, but you can setup your own fork of that repository for testing. (see [Testing](#testing))

## Features

- [x] Browse - shows the programming books and anime girls to choose and download from.
- [x] Logs - shows the background information like request status, loading, and saving images.
- [x] Settings - shows the parameters that can be changed to affect some program functions and data.
- [x] Cache - the saved texture resources in memory are skipped from requests, so thumbnails load instantly.
- [x] Animations - *spawn* and hover effects on thumbnails, tooltips pop in/out, custom effects on `Logs`.
- [x] Accessibility - settings that allow most people to use the program with ease.
- [x] Rate limit - mainly for testing purposes, but can also be applied on export. (see [Testing](#testing))
- [x] Live preview - buttons and thumbnails show at Editor startup and they don't affect the node tree.

![editor_debug_screenshot.png](.github/img/editor_debug_screenshot.png) 

| ![logs_screenshot.png](.github/img/logs_screenshot.png) | ![settings_screenshot.png](.github/img/settings_screenshot.png) | ![help_screenshot.png](.github/img/help_screenshot.png) |
|-|-|-|

### Accessibility

- Reduced motions - better known as *prefers-reduced-motion*, follows system's settings if animations are enabled or not. It overrides the `Enable animations` setting.

## Process

It basically requests the blob files through the entire repo, so we get `PackedByteArray` buffers which are then converted into readable `ImageTextures` (these are the image caches).

This means that it doesn't really download the images to any folder by default (only caches), and it will only save the images locally after you click on the thumbnails.

## Testing

By default, this program requests images from the [original repository](https://github.com/cat-milk/Anime-Girls-Holding-Programming-Books) by [cat-milk](https://github.com/cat-milk). However, you might hit the rate limit of 60 requests per hour immediately when testing this, so to make *countless* authenticated requests, you need to follow this setup instead:

1. Make your own fork of https://github.com/cat-milk/Anime-Girls-Holding-Programming-Books
2. Then, generate your Github Personal Access Token: https://github.com/settings/personal-access-tokens
3. Set the name, description, and expiration of your token.  
    1. Under the *Repository access* section, choose **Only select repositories** and select your fork earlier.
    2. Under the *Permissions* section, add permissions **Content** and **Metadata**
    3. Finally, generate your token. DO NOT CLOSE THE BROWSER TAB/WINDOW YET.
4. Run the project once to generate the directories.
5. Go to `~/Documents/GALerie/login` and add a JSON file in it, e.g. *auth.json*.
6. Add `{"owner":<YOUR GITHUB USERNAME>, "token":<YOUR TOKEN>}`
7. Just copy-paste your username and token to the json file and start testing!

To start requests without authentication, just delete your auth file and run the program again.

## License
Uses MIT license. See [LICENSE.md](LICENSE.md).

Icons used for the default theme resource `toggle_off.svg` and `toggle_on.svg` are under the famicon's [MIT License](https://github.com/familyjs/famicons/blob/main/LICENSE).