[Pendo](https://www.pendo.io/) is a tool for tracking user behavior within an app. Like Google Analytics, it lets you track page views, but you can also track individual element clicks (aka Features) without writing additional code.

Installation on Bubble.io
Pendo requires inserting a [Javascript snippet](https://support.pendo.io/hc/en-us/articles/360046272771-Developer-s-Guide-To-Installing-the-Pendo-Snippet) and then calling the initializer onto every page you want to add tracking.

In Bubble.io, I combined both together and stored an HTML Element inside of a reusable Reusable Element. I then added the Reusable Element into to Header Reusable Element for all my pages. 

I did this so I could use the "Insert Dynamic Data" option directly within the HTML Element editor, to populate the initializer with Current User information.

`
<script>
(function(apiKey){
    (function(p,e,n,d,o){var v,w,x,y,z;o=p[d]=p[d]||{};o._q=o._q||[];
    v=['initialize','identify','updateOptions','pageLoad','track'];for(w=0,x=v.length;w<x;++w)(function(m){
        o[m]=o[m]||function(){o._q[m===v[0]?'unshift':'push']([m].concat([].slice.call(arguments,0)));};})(v[w]);
        y=e.createElement(n);y.async=!0;y.src='https://cdn.pendo.io/agent/static/'+apiKey+'/pendo.js';
        z=e.getElementsByTagName(n)[0];z.parentNode.insertBefore(y,z);})(window,document,'script','pendo');

        // Call this whenever information about your visitors becomes available
        // Please use Strings, Numbers, or Bools for value types.
        pendo.initialize({
            visitor: {
                id:              window.bubble_session_uid   // Required if user is logged in
                // email:        // Recommended if using Pendo Feedback, or NPS Email
                // full_name:    // Recommended if using Pendo Feedback
                // role:         // Optional

                // You can add any additional visitor level key-values here,
                // as long as it's not one of the above reserved names.
            }
        });
})('a55404f3-9e73-4420-7332-bc98aca065df');
</script>
`

