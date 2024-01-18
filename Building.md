Welcome to the Matts wiki!



# Building Ship of Harkinian

## Windows

Requires:
  * At least 8GB of RAM (machines with 4GB have seen complier failures)

[Cmake](https://cmake.org/download/) Click add cmake to system path

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/5bf99d05-d884-441e-890d-0f4ef21195a6)

[Git scm](https://git-scm.com/download/win) you need this installed!

[Python](https://www.python.org/downloads/) Click Add to Path During install!

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/ca078938-66c7-4a67-9cd6-6f96487af548)

[Visual Studio Community 2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false)

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/80c49fe1-d712-423c-8fb3-f283ee15c638)

Next we open up Windows Terminal 

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/82ba4e84-2435-4b23-9dfc-36113fc44e34)

Type 

```
git clone --recursive https://github.com/HarbourMasters/Shipwright
```
![image](https://github.com/RyzenDew/Shipwright/assets/84041391/d034e071-3662-4e6d-902d-a848a1963ec7)

Next type 
```
cd Shipwright
```
hit enter and you are sent into the directory with the code.

Next Type
```
& 'C:\Program Files\CMake\bin\cmake' -S . -B "build/x64" -G "Visual Studio 17 2022" -T v142 -A x64
```

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/6e98af0b-78dc-4b3f-80f9-e65afe0c3994)


To generate the .sln needed to compile in visual studios

last head to the build folder and inside open the x64 folder and double click the .sln

![image](https://github.com/RyzenDew/Shipwright/assets/84041391/da608228-2351-4c13-b3a3-5dc183bde850)





