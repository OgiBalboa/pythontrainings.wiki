[TR]
Bazı modülleriniz yeni Python versiyonları ile uyumlu olmayabilir. Veyahut, yeni Python versiyonuna geçerken eskisini de tutmak isteyebilirsiniz. Peki bu durumda Python versiyonları arasında geçişi nasıl yapacaksınız ?
Çok kolay, aşağıdaki kod satırı ile Python versiyon seçimini yapabilirsiniz.
````
sudo update-alternatives --config python
````

***

[EN]
Some of your modules might not be competible with newer Python versions, or you may want to keep your old Python when you upgrade with new one. So how can you change your default Python ?
Too easy, use the codes below to select version of Python.
````
sudo update-alternatives --config python
````

***
[Credit](https://stackoverflow.com/questions/43062608/how-to-update-alternatives-to-python-3-without-breaking-apt)