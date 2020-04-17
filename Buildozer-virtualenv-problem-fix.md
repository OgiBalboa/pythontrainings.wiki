## [TR]
* Virtualenv modülünde yapılan güncelleme sonrası buildozer'iniz düzgün çalışmıyorsa aşağıdaki script size yardımcı olabilir.
Buradaki sorun buildozerin venv'i güncellemek için sildikten sonra yükleyememesi bu sebeple deploy başladığından 5 saniye sonra el ile virtualenv kurulumu yapıyoruz.

***

## [EN]
* If your buildozer doesnt work properly after upgrading venv the script below can help your fixing your problem.
The problem is, buildozer cant install venv after deleting it for upgrade. Because of this, we install venv manually 5 secs later from start of the deploy. 

```python
import os
import time
import threading

def install_venv():
	time.sleep(5)
	os.system("pip install virtualenv==20.0.16")
	print("venv installed")
	
def deploy():
	os.system("buildozer -v android debug deploy run")
	print("Completed")

thread = threading.Thread(target = install_venv)
thread.start()
deploy()
```