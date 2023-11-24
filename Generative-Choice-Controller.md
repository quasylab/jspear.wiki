
This class implements ([Controller](https://github.com/quasylab/jspear/wiki/Controller/). 

The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is the controllers that runs with probability **p**.
* **rightController**, which is the controllers that runs with probability **1-p**.

Method **next** generates a random number.
If this number is less than **p**, then the method **next** of **leftController** is called, otherwise the method **next** of **rightController** is called.

