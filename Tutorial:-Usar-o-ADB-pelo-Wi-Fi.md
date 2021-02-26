- Lista de dispositivos
```adb devices```

- Iniciar o modo TCP/IP na porta 5555 (como exemplo)
```adb tcpip 5555```

- Identificar o dispositivo na rede
```adb shell ip addr show wlan0```

- Conectar no dispositivo
```adb connect <ip>:5555```
