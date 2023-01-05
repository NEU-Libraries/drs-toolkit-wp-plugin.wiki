
# TimelineJs
-------------

[TimelineJS](https://timeline.knightlab.com/docs/index.html) is an open-source tool that enables anyone to build visually rich, interactive timelines.

TimelineJS is great for pulling in media from different sources. Just throw in a link from Twitter, YouTube, Flickr, Vimeo, Google Maps or SoundCloud and TimelineJS will format it to fit perfectly. More media types will be supported in the future.

Creating one is as easy as filling in a Google spreadsheet or as detailed as JSON.

Usage <a name="usage"></a>
-----

However, if you want to substantially customize the visual presentation of your timeline, or integrate it with other parts of your page

There are three key things you need to include on your page to embed a timeline:

- A link tag loading the Timeline CSS.
- A script tag loading the Timeline javascript.
- A second script tag which creates a Timeline.

Creating your own JSON <a name="JSON"></a>
-----

You have something in your page which will put the data together, you can also pass a JSON object as the second argument.

Create the JSON according to [our specifications](https://timeline.knightlab.com/docs/json-format.html).

```php
 <script type="text/javascript">
            // make_the_json() is some javascript function you've written
            // which creates the appropriate JSON configuration
            var timeline_json = make_the_json(); 
            window.timeline = new TL.Timeline('timeline-embed', timeline_json);
</script>
```

Configuring TimelineJS options <a name="TimelineJS"></a>
-----

TL.Timeline offers an optional third parameter which you may use to pass in additional TimelineJS options.

```php
 <script type="text/javascript">
            var additionalOptions = {
              start_at_end: true,
              default_bg_color: {r:0, g:0, b:0},
              timenav_height: 250
            }

            timeline = new TL.Timeline('timeline-embed',
            'https://docs.google.com/spreadsheets/d/1cWqQBZCkX9GpzFtxCWHoqFXCHg-ylTVUWlnrdYMzKUI/pubhtml',
            additionalOptions);
</script>
```