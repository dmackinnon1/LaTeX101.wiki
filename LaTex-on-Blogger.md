
Blogger does not have native support for LaTeX, but you can use LaTeX in your Blogger blog posts by adding a script widget that loads MathJax.

### option 1 - a global setting.
In Layout, place an HTML widget on the page:

```
<script type="text/javascript" 
   async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.1/MathJax.js?
   config=TeX-MML-AM_CHTML">
   MathJax.Hub.Typeset();
</script>
```

Problem - the mobile view in blogger does not render the HTML widgets you add to the regular page.

### option 2 - per post
open the post editor and switch to the HTML view. Add the same snippet at the bottom of your post.
