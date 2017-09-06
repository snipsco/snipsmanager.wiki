## What is a Snipsfile?

The Snipsfile is a plain text file that declaratively describes your assistant. It contains a reference to the Snips assistant as created in the [Snips Console](https://console.snips.ai), and optionally as list of skills and various settings such as logging info and language.

A Snipsfile can be very simple:

```yaml
assistant_id: proj_01ap9812WUer9
```

A slightly more complex Snipsfile can look like this:

```yaml
assistant_id: proj_01ap9812WUer9
logging: True
microphone:
    identifier: respeaker
skills:
    - package_name: snipshue
      params:
          hostname: 192.168.100.20
          username: AzXYX391uurWWAzmMkff192Pwo
          light_ids: [1, 2, 3, 4]
    - package_name: snipssmartercoffee
```

## Supported fields

The Snipsfile adheres to [YAML syntax](https://en.wikipedia.org/wiki/YAML). Let us go through the various fields which are currently handled:

### `assistant_id`

```yaml
assistant_id: proj_01ap9812WUer9
```

This field indicates the identifier of your assistant. To obtain it, head over the the [Snips Console](https://console.snips.ai), select your assistant, right click on the "Download Assistant" button and select "Copy Link Address". The address is of the form _https://console.snips.ai/api/assistants/proj_XYZ/download_, and the part starting with `proj_` corresponds to the identifier.

### `logging`

```yaml
logging: True
```

If logging is enabled, your will be able to inspect detailed logs of the skills server, either when running `snipsskills run` on your own, or as output of the systemd scripts used to start the skills server at boot. In the latter case, logs are accessed via the command:

```sh
$ sudo journalctl -u snipsskills.service
```

### `microphone`

This section provides information about your microphone setup. It will handle setting up the adequate `.asoundrc` configuration, and write udev rules if required. If using a generic plug-and-play microphone, this section is not needed. Here is an example section for a ReSpeaker microphone:

```yaml
microphone:
    identifier: respeaker
    params:
        vendor_id: "2886"
        product_id: "0007"
```

The `vendor_id` and `product_id` fields are specific to ReSpeaker, and are found using the `lsusb` command.

In addition to the above ReSpeaker configuration, we support the Jabra microphone configuration:

```yaml
microphone:
    identifier: jabra
```

More custom configurations will be added in the future.

### `tts`

This section specifies the text-to-speech service you want to use.

```yaml
tts:
    service: snips
```

Currently, two values are supported:

- `snips`: This is the in-house Snips TTS engine, based on Pico. It is on-device, so it does not require network connectivity.
- `google`: This is Googles Cloud Speech TTS engine. It works in the cloud, and requires a network connection.

### `mqtt_broker`

By default, the Snips SDK launches an MQTT broker locally, listening on port 9898. You may optionally tell the SDK to use another MQTT broker, in which case you would want to also change the skills service to point to that broker. This is done as follows:

```yaml
mqtt_broker:
    hostname: 192.168.1.22
    port: 1883
```

Here, `hostname` can either be an IP address or a hostname.

### `skills`

You may want your assistant to react in specific ways upon receiving an intent from the Snips SDK. This is done by binding skills to intents as follows:

```yaml
skills:
    - package_name: snipshue
        pip: snipshue=0.1.6
        params:
            hostname: 192.168.163.96
            username: CMMlKq4SjrHa8lpnrMxoFmMG2B1Ewvl3
            light_ids: [1, 2, 3, 4]
    - package_name: snipssmartercoffee
        class_name: SnipsSmarterCoffee
        pip: snipssmartercoffee
        params:
            hostname: 192.168.163.105
    - package_name: snipsfakeweather
        pip: snips-skill-fakeweather
        requires_tts: True
```

Let's dive deeper into how skills are handled in the Snipsfile.

## Skills

Skills are functions which are executed after an intent is detected. For instance, if trained to do so, your assistant may react to the utterance "Turn on the lights" and detect, say, a `LightsOn` intent. In the Snipsfile, you can tell your assistant to react to this intent by binding it to a skill which actually turns on the lights (e.g. with the Philips Hue API). In its simplest form, this is done as follows:


## Skills
Each skill is defined in a Snipsspec file that contains the specific configuration for each skill.
* `package_name`: The name of the skill
* `class_name`: The class handler of the skill
* `pip`: The pip package containing the skill
* `params`: Specific configuration parameters
* `intents`: A list of intents  
  * `intent`: The name of the intent
  * `action`: The name of the function (handler) that is called when the intent is recognised

## Snipsspec file
The Snipsspec is a file contained in every skill that defines the behaviour and the parameters required for its proper functioning. Example (Philips Hue Snipsspec):

    package_name: snipshue
    class_name: SnipsHue
    description: Philips Hue skill for Snips
    parameters: ["hostname", "username", "light_ids"]
    intents:
      - intent: DeactivateObject
        action: "turn_off"
      - intent: ActivateLightColor
        action: >
          {%
          if intent.objectColor != None:
            skill.set_color_name(intent.objectColor)
          else:
            skill.turn_on()
          %}



## Example Snipsfiles

- Philips Hue skill

      skills:
      - package_name: snipshue
        class_name: SnipsHue
        pip: snipshue=0.1.2
        params:
          hostname: 192.168.163.96
          username: XyWT7TlG3RkMAzbKRt4fWpHEo1Tudu
          light_ids: [1, 2, 3, 4]
        intents:
          - intent: DeactivateObject
            action: "turn_off"
          - intent: ActivateLightColor
            action: "turn_on"
    
- Fake Weather assistant

        skills:
        - package_name: snipsfakeweather
          pip: snips-skill-fakeweather
          requires_tts: True

- Play music stored in the device

        skills:
        - package_name: snipslocalmusic
          class_name: SnipsLocalMusic
          pip: snipslocalmusic
          intents:
          - intent: PlayMusicCreativeWorkIntent
            action: "play"
          - intent: StopMusicCreativeWorkIntent
            action: "stop"
          - intent: SuspendMusicCreativeWorkIntent
            action: "pause"
          - intent: ResumeMusicCreativeWorkIntent
            action: "resume"