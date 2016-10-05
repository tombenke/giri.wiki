# Experimental page for embedding SVG into the page

<embed id="jessy" src="https://github.com/tombenke/giri/blob/master/docs/giri.svg" type="image/svg+xml" width="1000px" style="border: 1px solid black" />
<a href="javascript:f()">Click me</a>
<script>
function f() {
    var svg = document.getElementById('jessy');
    var doc, win;
    try {
        doc = svg.getSVGDocument();
    }
    catch(exception) {
        alert('The GetSVGDocument interface is not supported');
    }
        if (doc && doc.defaultView)
            win = doc.defaultView;
        else if (jessy.window)
            win = jessy.window;
        else try {
                win = jessy.getWindow();
            }
        catch(exception) {
                alert('The DocumentView interface is not supported\r\n' +
                      'Non-W3C methods of obtaining "window" also failed');
            }
            win.skipEffects(1);
        }
</script>
