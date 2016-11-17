* [Learn How Script Tags and Document Ready Work](https://www.freecodecamp.com/challenges/learn-how-script-tags-and-document-ready-work)
```HTML
<script>
  $(document).ready(function() {
  });
</script>
```
*  [Target HTML Elements with Selectors Using jQuery](https://www.freecodecamp.com/challenges/target-html-elements-with-selectors-using-jquery)  
*Make the buttons bounce*
```HTML
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
  });
</script>
```
*  [Target Elements by Class Using jQuery](https://www.freecodecamp.com/challenges/target-elements-by-class-using-jquery)  
*Make all elements with the class* `well` *shake*
```HTML
<script>
  $(document).ready(function() {
    $(".well").addClass("animated shake");
  });
</script>
```
*  [Target Elements by ID Using jQuery](https://www.freecodecamp.com/challenges/target-elements-by-id-using-jquery)  
*Make the button named* `#target3` *fadeout*  
```HTML
<script>
  $(document).ready(function() {
    $("#target3").addClass("animated fadeout")
  });
</script>
```
*  [Target the same element with multiple jQuery Selectors](https://www.freecodecamp.com/challenges/target-the-same-element-with-multiple-jquery-selectors)   
*Three ways of targeting elements: by type:* `$("button")` *, by class:* `$(".btn")` *, and by id* `$("#target1")`
```HTML
<script>
  $(document).ready(function() {
    $("button").addClass("animated");
    $(".btn").addClass("shake");
    $("#target1").addClass("btn-primary")
  });
</script>
<!-- Only change code above this line. -->
<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>
```
*  [Remove Classes from an element with jQuery](https://www.freecodecamp.com/challenges/remove-classes-from-an-element-with-jquery)   
*Remove Classes for specific elements*
```HTML
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
    $("button").removeClass("btn-default");
  });
</script>
```
*  [Change the CSS of an Element Using jQuery](https://www.freecodecamp.com/challenges/change-the-css-of-an-element-using-jquery)  
*change the CSS of an HTML element directly with jQuery using* `.css()`
```HTML
<script>
  $(document).ready(function() {
    $("#target1").css("color","red");
  });
</script>
```
*  [Disable an Element Using jQuery](https://www.freecodecamp.com/challenges/disable-an-element-using-jquery)  
*Change the non-CSS properties of HTML elements with jQuery (ex - disabling buttons - #target1)*
```HTML
<script>
  $(document).ready(function() {
    $("#target1").prop("disabled", true);
  });
</script>
```
*  [Change Text Inside an Element Using jQuery](https://www.freecodecamp.com/challenges/change-text-inside-an-element-using-jquery)  
*jQuery has a function called* `.html()` *that lets you add HTML tags and text within an element.*
```HTML
<script>
  $(document).ready(function() {
    $("#target4").html("<em>#target4</em>");
  });
</script>
```
`<em></em>` means emphasize
*  [Remove an Element Using jQuery](https://www.freecodecamp.com/challenges/remove-an-element-using-jquery)  
*jQuery has a function called* `.remove()` *that will remove an HTML element entirely*
```HTML
<script>
  $(document).ready(function() {
    $("#target4").remove();
  });
</script>
```
*  [Use appendTo to Move Elements with jQuery](https://www.freecodecamp.com/challenges/use-appendto-to-move-elements-with-jquery)  
*jQuery has a function called* `appendTo()` *that allows you to select HTML elements and append them to another element.(appending the target 2 button from left-well to right-well)*
```HTML
<script>
  $(document).ready(function() {
    $("#target2").appendTo("#right-well");
  });
</script>
```
*  [Clone an Element Using jQuery](https://www.freecodecamp.com/challenges/clone-an-element-using-jquery)   
*jQuery has a function called* `clone()` *that makes a copy of an element.*
```HTML
<script>
  $(document).ready(function() {
    $("#target5").clone().appendTo("#left-well");
  });
</script>
```
Ex) `$("#target2").clone().appendTo("#right-well");`
This involves sticking two jQuery functions togethe called function chaining and it's a convenient way to get things done with jQuery.
*  [Target the Parent of an Element Using jQuery](https://www.freecodecamp.com/challenges/target-the-parent-of-an-element-using-jquery)   
*Every HTML element has a parent element from which it inherits properties.*   
Ex) your jQuery Playground `h3` element has the parent element of `<div class="container-fluid">`, which itself has the parent body.
```HTML
<script>
  $(document).ready(function() {
    $("#target1").parent().css("background-color","red")
  });
</script>
```
*  [Target the Children of an Element Using jQuery](https://www.freecodecamp.com/challenges/target-the-children-of-an-element-using-jquery)   
*jQuery has a function called* `children()` *that allows you to access the children of whichever element you've selected.*
```HTML
<script>
  $(document).ready(function() {
    $("#right-well").children().css("color","orange");
  });
</script>
```
*  [Target a Specific Child of an Element Using jQuery](https://www.freecodecamp.com/challenges/target-a-specific-child-of-an-element-using-jquery)   
*jQuery uses CSS Selectors to target elements.* `target:nth-child(n)` *css selector allows you to select all the nth elements with the target class or element type.*
```HTML
<script>
  $(document).ready(function() {
    $(".target:nth-child(2)").addClass("animated bounce");
  });
</script>
```
*  [Target Even Numbered Elements Using jQuery](https://www.freecodecamp.com/challenges/target-even-numbered-elements-using-jquery)  
*Note that jQuery is zero-indexed, meaning that, counter-intuitively, :odd selects the second element, fourth element, and so on.*  
```HTML
<script>
  $(document).ready(function() {
    $(".target:even").addClass("animated shake");
  });
</script>
```
*  [Use jQuery to Modify the Entire Page](https://www.freecodecamp.com/challenges/use-jquery-to-modify-the-entire-page)  
*jQuery can target the* `body` *element as well.*  
```HTML
<script>
  $(document).ready(function() {
    $("body").addClass("animated hinge");
  });
</script>
```
