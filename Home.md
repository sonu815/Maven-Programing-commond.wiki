Welcome to the Maven-Programing-commond wiki!
<!DOCTY html>
  <html>
      <head>
          <title>Enter The Calculation</title>
         <link rel="stylesheet" href="https://pyscript.net/letest/pyscript.css" />
    <script defer src="https://pyscript.net/alpha/pyscript.js"></script>
      </head>
          <body>
              <script>
                  function add()
                  {
                      var n1=parseInt(document.getElementById("t1").value);
                      var n2=parseInt(document.getElementById("t2").value);
                          document.getElementById("d1").innerHTML=n1+n2;
                  }  
                   function sub()
                  {
                      var n1=parseInt(document.getElementById("t1").value);
                      var n2=parseInt(document.getElementById("t2").value);
                          document.getElementById("d1").innerHTML=n1-n2;
                  }  
                   function multi()
                  {
                      var n1=parseInt(document.getElementById("t1").value);
                      var n2=parseInt(document.getElementById("t2").value);
                          document.getElementById("d1").innerHTML=n1*n2;
                  }  
                   function div()
                  {
                      var n1=parseInt(document.getElementById("t1").value);
                      var n2=parseInt(document.getElementById("t2").value);
                          document.getElementById("d1").innerHTML=n1/n2;
                  }  
              </script>
                  <h1>Enter The Calculation Number :</h1>
              <form>
                  <label>Enter The 1st Number :</label>
                 <input type="text" id="t1" placeholder="Enter The 1st Number:">
                  <br><br>
                  <label>Enter The 2nd Number :</label>
                 <input type="text" id="t2" placeholder="Enter The 1st Number:">
                     <br><br>
                  <button type="button" onclick="add()">Addition</button>
                  <button type="button" onclick="sub()">Subtraction</button>
                    <br><br>
                  <button type="button" onclick="multi()">Multiplication</button>
                  <button type="button" onclick="div()">Division</button>
                  <p id="d1"></p>
              </form>
          
      </body>
</html>