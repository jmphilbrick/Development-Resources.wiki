Pulled from:  [LESS Tutorial](http://verekia.com/less-css/dont-read-less-css-tutorial-highly-addictive/)

## Variables
<pre>
@lightRed:   #fdd;
@lightGreen: #dfd;
@lightBlue:  #ddf;
 
@defaultThemeColor:@lightGreen;
 
.shape{
    display:inline-block;
    width:200px;
    height:200px;
    background:@defaultThemeColor;
    margin:20px;
}
</pre>

## Mixins
<pre>
.Round{
    -webkit-border-radius:9999px;
       -moz-border-radius:9999px;
            border-radius:9999px;   
}
 
#shape1{
    .Round;
}
</pre>

### Mixins w/parameters
<pre>
@defaultRadius:30px;
 
.RoundedShape(@radius:@defaultRadius){
    -webkit-border-radius:@radius;
       -moz-border-radius:@radius;
            border-radius:@radius;  
}

.Round{
    .RoundedShape(9999px);
}
 
.RoundedSquare(@radius:@defaultRadius){
    .RoundedShape(@radius);
}
</pre>


## Operations
<pre>
@defaultShapesWidth:200px;

@borderSize:@defaultShapesWidth * 0.1;

@defaultThemeColor:@lightBlue;
@borderColor:@defaultThemeColor - #222;

border:@borderSize solid @borderColor;

</pre>

## Color Functions
* darken() and lighten(), which add some black or white,
* saturate() and desaturate(), to make a color more “colorful” or more “grayscale”,
* fadein() and fadeout(), to increase or reduce transparency,
* and spin(), which modifies the hue of the color.

<pre>
@borderColor:desaturate(@defaultThemeColor, 100%);
</pre>

## Nested Rules
<pre>
.shape{
    &:hover{
        background:@lightRed;
    }
}
</pre>

## Importing
<pre>
@import “colors.less”;
</pre>
or
<pre>
@import “colors”;
</pre>

### General Guidelines for Organization
Seperate Less Files to manage
* CSS Reset or normalization,
* Colors,
* Fonts and typography,
* UI Elements,
* The main styles of the page,
* …and any other relevant group of rules depending on your project.
