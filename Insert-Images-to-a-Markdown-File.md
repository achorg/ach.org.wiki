This guide will help you add images to a Markdown file within `ach.org/`. 

> [!Note]
> These instructions assume you have a cloned copy of the `ach.org` GitHub repository open in your code editor of choice.


## Uploading Your Own Images
Images for the ACH website live under the `src/images` folder. Here's a map of the directories where images live on the site: 

```
src/
└── images/
    ├── ach-wp-images/
    ├── news/
    │   └── 10-26/
    └── officers/
```

* `ach-wp-images/` ––> images used in old WordPress site content. 
* `news/` ––> all **News Pages** images
* `news/10-26/` ––> images for **News Pages** published in October 2026.
* `officers/` ––> profile images for all officers, as displayed in [About > Officers and Council Members](https://ach.org/about/officers/)

Add your image files to whichever directory best fits your content's context. If you're writing a **News Page** for a month that doesn't have a folder yet, create a folder following the established naming pattern and add your images there. 


## Markdown Syntax 
Inserting an image file in your Markdown file can be done in one step after uploading it. In a line of your choice, use the following syntax:

For images inside the `src/images/` directory:
```
![Alt text here](/images/file/path/example.jpg)
```
For images from external sites, use a URL instead of a relative file path:
```
![Alt text here](https://example-adress.com/image0000.jpg)
```

Please don't forget to add alt text for all your images. This should be a brief description of the image's content, for example, "An images of a tabby cat sleeping." 

For more examples, see Lisa Tagliaferri's [guide to images in Eleventy Markdown](https://ltagliaferri.github.io/dh-rutgers-2022/blog/how-to-add-images-and-links/).
<br><br>


## Images with captions and HTML/Markdown conflicts
Adding captions to an image will require using HTML tags instead of Markdown markup: 
```
<figure>
   <img src="/images/example.jpg" alt="Brief image description."/>
   <figcaption>Figure 1. This is a caption.</figcaption>
</figure>
```

> [!WARNING]
> DO NOT mix Markdown and HTML syntax. This will cause a rendering error: the page layout and styles won't show up as expected. Follow the Markdown example unless you need to add captions. Use only HTML syntax to add captioned images. 
<br><br>

> [!IMPORTANT]
> Don't forget run the site on a local server to test that changes look as expected before publishing! 
