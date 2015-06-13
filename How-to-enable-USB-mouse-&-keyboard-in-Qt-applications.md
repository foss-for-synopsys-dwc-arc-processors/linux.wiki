**Qt4**
```bash
export QWS_MOUSE_PROTO=USB:/dev/input/event0
export QWS_KEYBOARD=usb:/dev/input/event0
```

**Qt5**
```
./myapp -platform linuxfb -plugin evdevkeyboard -plugin evdevmouse -plugin evdevtouch
```
