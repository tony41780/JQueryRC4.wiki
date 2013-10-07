Sample functions used to encrypt/decrypt 
[Demo](http://0061276.netsolhost.com/tony/rc4doc.html)


    function encrypt(){  

       $('#cipher').val(  

 		$.rc4EncryptStr(	$('#text').val(),	$('#key').val()	)  

       );  

    }  

    function decrypt(){  

       $('#text').val(  

 		$.rc4DecryptStr(	$('#cipher').val(),	$('#key').val()	)  

       );  
    }  


## Code to encrypt values in textarea
    $(document).ready(function(){
       $('.testrc4').rc4({"key":"Testing"});
       $('.testrc4de').rc4({"key":"Testing","method":"decrypt"});
    });

##Code to encrypt text contained within DIV 
    $(document).ready(function(){
       $('.testrc4').rc4({"key":"Testing"});
       $('.testrc4de').rc4({"key":"Testing","method":"decrypt"}); //look familiar?
    });