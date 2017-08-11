If you get the following error after running the `snipsskills run` command,

    File "..libusb1.py", line 595, in _check raise USBError(_strerror(ret), ret, _libusb_errno[ret])
    usb.core.USBError: [Errno 13] Access denied (insufficient permissions)

Disconnect the respeaker from the USB port and plug it again.


I got a Docker permission error: 
```bash
docker: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post http://%2Fvar%2Frun%2Fdocker.sock/v1.29/containers/create?name=snips: dial unix /var/run/docker.sock: connect: permission denied.
```

Solution: Logout and Login to refresh user's permissions