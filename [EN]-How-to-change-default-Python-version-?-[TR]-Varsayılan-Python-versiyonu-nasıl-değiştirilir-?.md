[TR]
Bazı modülleriniz yeni Python versiyonları ile uyumlu olmayabilir. Veyahut, yeni Python versiyonuna geçerken eskisini de tutmak isteyebilirsiniz. Peki bu durumda Python versiyonları arasında geçişi nasıl yapacaksınız ?
Çok kolay, aşağıdaki kod satırı ile Python versiyon seçimini yapabilirsiniz.
````
sudo update-alternatives --config python
````
Eğer bu kod ile yüklediğiniz python versiyonunu bulamazsanız aşağıdaki kodu deneyin( x yerine versiyon numarasını giriniz.)
````
alias python='/usr/bin/python3.x'
````

***

[EN]
Some of your modules might not be competible with newer Python versions, or you may want to keep your old Python when you upgrade with new one. So how can you change your default Python ?
Too easy, use the codes below to select version of Python.
````
sudo update-alternatives --config python
````
If above code deosnt work for you, you can try this :
````
alias python='/usr/bin/python3.x'
````


***
[Credit](https://stackoverflow.com/questions/43062608/how-to-update-alternatives-to-python-3-without-breaking-apt)