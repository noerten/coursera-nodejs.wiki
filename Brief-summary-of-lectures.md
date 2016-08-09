### Node Modules
* Each file in Node is its own module
* The _module_ variable gives access to the current module definition in a file
* The _module.exports_ variable determines the export from the current module
* The _require_ function is used to import a module
![](http://image.prntscr.com/image/ab2f97c0eed34cd195615519ee9e927d.png)
![](http://image.prntscr.com/image/03e2303ce34b4dc38e9f2b2b78f1988d.png)
![](http://image.prntscr.com/image/3c523df7cbd145b69f52f16775f59dbe.png)
![](http://image.prntscr.com/image/8e9df69b424a45018841d36ca553ce90.png)
![](http://image.prntscr.com/image/12a987f1ffd747a29eab20b36a79363a.png)
![](http://image.prntscr.com/image/db1a21bb00ed4762a90f72f4472b124a.png)
![](http://image.prntscr.com/image/605c6edcce204b0b8d4e424f96a3c664.png)
example
```javaScript
module.exports = function(x,y,callback) {
  try {
    if (x < 0 || y < 0) {
        throw new Error("Rectangle dimensions should be greater than zero: l = "
                            + x + ", and b = " + y);
    }
    else
         callback(null, {
            perimeter: function () {
        		   return (2*(x+y));
			},
            area:function () {
        		    return (x*y);
			}
    });
  }
  catch (error) {
        callback(error,null);
  }
}
```

```javaScript
var rect = require('./rectangle-2');

function solveRect(l,b) {
    console.log("Solving for rectangle with l = "
                + l + " and b = " + b);
    rect(l,b, function(err,rectangle) {
        if (err) {
	    console.log(err);
	}
	else {
	    console.log("The area of a rectangle of dimensions length = "
                 + l + " and breadth = " + b + " is " + rectangle.area());
            console.log("The perimeter of a rectangle of dimensions length = "
                 + l + " and breadth = " + b + " is " + rectangle.perimeter());
	}
    });
};
```