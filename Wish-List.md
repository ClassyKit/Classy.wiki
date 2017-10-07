## Apply alpha to color defined by another variable
@binyamg posits "if we have $base-color, can we say rgba($base-color, 0.75)? $base-color being a hex or rgb value."  
@keithnorm adds "I think it would be cool to have darken and lighten functions to act on a base color as well." He provides the following example:

    UIButton {
      background-color[state: normal]: $blue
      background-color[state: highlighted]: lighten($blue, 20%)
    }
