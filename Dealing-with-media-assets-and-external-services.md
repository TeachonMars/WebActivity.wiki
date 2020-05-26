# Different types of assets
The assets used by your content can be in various forms. We are talking about images, videos and other multimedia files of course but we are also talking about the CSS and Javascript files that your content require to work properly.

Depending on where the assets is stored, you will have to consider different rules to make sure it works properly on the Teach on Mars platform. An assets is either local or remote:
* local: the asset is part of the content, and is stored in the same ZIP package as the other files
* remote: the asset is not part of the content but can be reached and imported from the Internet.


# Rules for local assets

## Watch the weight

The total weight of a training course in Teach on Mars cannot exceed 200Mb. This limit is not per activity, it's for the whole training course, so you need to be careful with your media, especially videos which need to be optimised.

## Use relative links and paths

Every assets (image, video, JS or CSS file, etc.) should be imported in the content using relative paths. It means, you shouldn't use something like that:

    <script type="text/javascript" src="/js/main.js"></script>

But instead, use:

    <script type="text/javascript" src="./js/main.js"></script>


More to come...

// Local vs remote

// Local
-> Use relative paths (images, videos, CSS files, JS files) 
-> Be careful of the weight of the media (especially videos)



// Remote
-> Use URLs
-> consider the assets might not be accessible
-> Test with internet connection disabled