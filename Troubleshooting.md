## Respeaker

While running `snipsskills run`, you may get the following error:

```sh
usb.core.USBError: [Errno 13] Access denied (insufficient permissions)
```

This is fixed simply by disconnecting the Respeaker from the USB port, reconnecting and running `snipsskills run` again.
