 
**Intialization**

 `let picker=$('#img_picker').imgPicker({containment:$('#containment')});`
 
***

`#img_picker` should be a button element and `#containment` must be a a block element in which image going to appear on adding. By default it initialize plugin with a  'upload' and 'add form web' option.
***

once initialized it return a object with following keys

***

 ` resize:function(src) /*it takes an argument 'src' which is the url of the image which is to be edited,it returns
                      src of the edited image */,
   edit:function(src) /*it takes an argument 'src' which is the url of the image which is to be edited,it returns
                      src of the edited image */,
   show:fuction() //fire up the modal,
   image:{} //object containing meta data for image`
  
 ** eg** :`picker.show` fires the modal.

**options**

* **resize**       It accepts a number, which determine at which max width image should be resized. If you don't want                                
                   to resize then do not configure this option. Default is none. 

* **formate**      it is an array of image formats separated by ','. 
                   **eg**: `formate:['png',''jpg]`.
                   **note**: It do not support 'svg' and 'gif' formates.

* **containment**  it should be a dom block element in which is image going to appear while adding.
                   **eg**: `containment:$('#containment')`


* **preset**       it is an array of object which contains two keys 'label' and 'urlSet'. 'label' is the name of 
                   preset and 'urlSet' is an array of urls of images.
                   **eg**: ` preset:[
                              {
                               label:'Popular Images',
                               urlSet:["src/img/furniture.jpg","src/img/kitchen.jpg","src/img/painting.jpg"]
                              }
                                   ]`
                   in the above example we set a preset with name 'Popular Images' which has three images. simlarly
                   you can configure more than one preset  

* **done(image)**  It is an callback which fires on when a image is successfully uploaded. parameter `image` is an 
                   object with keys 'original','resized' and 'edited'. These three keys are also object with keys 
                   which contains mete data like 'width','height','url' etc.

* **edit(src)**    it is an callback which fires on edit event. You can fire edit event by `picker.edit(src)` where 
                   src is the url of the image which is to be edit. edit event return 'src' of the edited image.

* **search**       `{
                     minChar:3 //number of minimum length of keyword to search for(default is 3),
                     autocomplete:function(char){return ['man','animal'];}, //'char' is the keyword to search. 
                                                                           //it should return an array which contains 
                                                                           //suggestions
                     data:function(keyword){return ['man','animal'];}, //'keyword' is the term to search. 
                                                                           //it should return an array which contains 
                                                                           //suggestions
                     onScroll:function(){return ['man','animal'];}  
                                                                           //it should return an array which contains 
                                                                           //suggestions 
                    }`   
                    **note** : for more better understanding please see the demo's index.html file.