# Image Sources
An image source is a destination where Nya requests pictures and gifs from. The standard image sources are defined in [ImageSources.json](https://github.com/Sirspam/Nya/blob/main/ImageSources.json), which is stored in the root of this repo.

## Custom Image Sources
Custom image sources can be defined in the CustomImageSources.json, stored in `..\Beat Saber\UserData\Nya\CustomImageSources.json`. This json follows a similar schema to ImageSources.json. The main difference is that CustomImageSources has a _comment field, this is purely for the user's sake as this value isn't read by the plugin. All APIs should be added into the Sources dictionary as [ImageSourceEntries](https://github.com/Sirspam/Nya/blob/main/Nya/Entries/ImageSourceEntry.cs).

### JSON Entries
`_comment` - This is a informational entry which directs the user to this documentation. The mod does not read this value.

`Sources` - A dictionary which stores a string key and [ImageSourceEntry](https://github.com/Sirspam/Nya/blob/main/Nya/Entries/ImageSourceEntry.cs) value, with the key being the API name.

``Url`` - A string representing the URL for an API

``ResponseType`` - A [ResponseType](https://github.com/Sirspam/Nya/blob/main/Nya/Entries/ImageSourceEntry.cs#L9) enum which specifies how Nya should expect a response from the API, values include:
* URL - A request response should be a link pointing to the requested image
* Image - A request response should be the requested image

``UrlResponseEntry`` - **Only required if ResponseType is URL.** A string which specifies the entry in the API response that contains the URL to the image.

``Token`` - **⚠️ NOT TESTED! Please report any issues.** Optional string property, specifies a token to use when making requests to the API, Intended for authentication purposes

``QueryParameters`` **⚠️ NOT TESTED! Please report any issues.** Optional string property, specifies query parameters to append to the URL when making requests to the API, Intended for authentication purposes

``SfwEndpoints`` A string valued list of SFW endpoints which the API supports, must be populated

``NsfwEndpoints`` A string valued list of NSFW endpoints which the API supports. List can be empty but is required

### JSON File Example
This example demonstrates how to add support for [Cataas](https://cataas.com/) to Nya. Copy the code below and paste it into your CustomImageSources.json file.
```
{
  "_comment": "Here you can add your own APIs to Nya! More info: https://github.com/Sirspam/Nya/wiki/Adding-Custom-Image-Sources",
  "Sources": {
    "Cataas": {
      "Url": "https://cataas.com/",
      "ResponseType": "Image",
      "SfwEndpoints": [
        "cat"
      ],
      "NsfwEndpoints": []
    }
  }
}
```
