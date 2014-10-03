<h2>arcGetURLData</h2>
<h4>Description</h4>
Returns the data from a section of the URL.
<h4>Parameters</h4>
No parameter will return an array containing all the data from the URL.
"Module" would return the module being used.
"dataX" would return that section of the URL, where X is equal to 1 > infinite.
<h4>Usage</h4>
<code>URL: www.mydomain.com/mymodule/para1/para2/</code>

<code>echo arcGetURLData("data2"); would output para2.</code>