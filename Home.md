Welcome to the newrepo wiki!
# hello
dkjvnkv
`* 1. > 
***
## hiii
njlkjlk
### bye

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-a10f9108-7fff-6ee9-cdf2-2c330ddb0210"><div dir="ltr" style="margin-left:0pt;" align="left">

module d_ff( d , clk , reset , q ,qb); <br>
input d, clk, reset ; <br>
output q,qb;<br>
reg q,qb;<br>
always @ ( posedge clk orposedge reset) <br>
begin <br>
if (reset) <br>
begin <br>
q = 1'b0; <br>
qb=~q; <br>
end <br>
else <br>
begin <br>
q = d; <br>
qb=~q; <br>
end <br>
end
<br>
endmodule
--


</div><br /></b><!--EndFragment-->
</body>
</html>