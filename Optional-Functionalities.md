This page gives detailed information about the different optional parameters that can be invoked.

## CitGML translation before processing
If this functionality is invoked, the CityGML datasets in the input folder are translated into a local coordinate system before any further processing. The implementation of this function is motivated by numerical instabilities of the conversion functionality. For some datasets (e.g the [FZK House](https://www.citygmlwiki.org/index.php?title=FZK_Haus)) numerical instabilities can cause errors due to the high absoulte coordinate values. The idea of this translation function is to reduce the absolute value of the coordinates by performing a translation into a local coordinate system. the following graphic gives an example on the effect of using this optional functionality.

![Better_Window](https://user-images.githubusercontent.com/44395224/235750325-041b6144-0a08-46b0-8e9d-f0566aa6f501.png)

The image on the left side displays the circular window without translation into a local CRS. the image in the right side shows, how the translation into a local CRS has improved the result.

The concept of the implementation is summarized in the following diagram: 

![Translation_Workflow drawio](https://user-images.githubusercontent.com/44395224/235760922-107ba3cf-ffd8-420b-a347-3aa5450e20a5.svg)
