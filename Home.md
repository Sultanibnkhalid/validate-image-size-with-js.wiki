# Welcome to the validate-image-size-with-js wiki!
## this simple example show you how to chick image size and other keyboard events using java script
**let's take a look at the code**

***

## html content
form  contains some inputs felds
`
<body>
	
	<form   id="form1" action="#" onsubmit="return CheckFormInput()" >
	<label>birthdate:</label>
     <br>
	<div id="co1">
	<div class="d1">
	<label for="monthtext">month</label>
	<input id="monthtext" type="text"  maxlength="2"   value="01" pattern="[0-9]{2}"   onkeypress="Func1()" required >
		</div>
	<div class="d1">
	<label for="daytext">day</label>	
	<input id="daytext" type="text"  pattern="[0-9]{2}"  maxlength="2" value="01"  onkeypress="Func2()"  required>
	   </div>
	<div class="d1">
    <label for="yeartext">year</label>
    <input id="yeartext" type="text" pattern="[0-9]{4}"  maxlength="4" value="1997"  onkeypress="Func3()" required>
     </div>
          </div>
    <br>
    <label>Add image:</label>
	<input  id="p_img" type="file"   accept="image/jpg"  name="image"    required  > 
     <br>
	<input  type="submit" value="إرسال">
        <p id="error_message"></p>
	</form>	
	
`

***

event `onkeypress` which excute  whine user hold on a key
that run function `func2` that hold key value
`

function Func1(){
       
if(event.keyCode<48||event.keyCode>57||(document.getElementById("monthtext").value + (event.keyCode%48)>12)){
      event.returnValue=false;		}
		
		
	}
`

***

## then function `CheckFormInput()"`
which excute when form is submited 
that take the image from the form and chick it
`var chechphoto=document.getElementById("p_img");
`
indecate image fild
`
 var reader=new FileReader();
    reader.readAsDataURL(chechphoto.files[0]);
    
    reader.onload=function(e){
        //متغير يحتوي الصورة
        var image=new Image();
        image.src=e.target.result;
        //الحدث onload يحدث اثناء العملية الحالية 
        image.onload=function(){
            
            var height=this.height;
            var width=this.width;
            
            if(height>600||width>600 ||height<600||width<600){
                // document.getElementById("error_message").innerHTML="must choose 600*600 image size";
               alert("must choose 600*600 image size");
                return false;
            }
            else{
                alert("success")
                return true;
            }
`
see complete code[complete html  code](https://github.com/Sultanibnkhalid/validate-image-size-with-js)