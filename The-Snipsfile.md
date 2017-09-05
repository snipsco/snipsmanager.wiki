What is the Snipsfile?

The Snipsfile is a plain text file allowing you to declaratively describe your assistant. It contains a reference to the Snips language models as created in the [Snips Console](https://console.snips.ai), to the skills to add and various settings such as logging info and language.

## Simple Snipsfile

    assistant: https://external-gateway.snips.ai/v1/registry/assistants/proj_9po3YAeBV/download?apiToken=BJWb0fIsC
    locale: en_US
    logging: True
    microphone:
      identifier: respeaker
      params:
        vendor_id: "2886"
        product_id: "0007"
    default_location: Paris,fr
    tts:
      service: snips
    mqtt_broker:
      hostname: localhost
      port: 9898
    skills:
      - package_name: snipshue
        pip: snipshue=0.1.6
        params:
          hostname: 192.168.163.96
          username: XyWT7TlG3RkMAzbKRt4fWpHEo1Tudu
          light_ids: [1, 2, 3, 4, 5, 6]
      - package_name: snipssmartercoffee
        class_name: SnipsSmarterCoffee
        pip: snipssmartercoffee
        params:
          hostname: 192.168.163.105
        intents:
        - intent: BrewCoffee
          action: "brew"


## Details

The Snipsfile is written in [YAML](https://en.wikipedia.org/wiki/YAML) format and supports the following fields:
* `assistant`: The URL of the assistant created in the [console](https://console.snips.ai). To get the URL, just go to the console, select the intent, and copy the URL of the "Download Assistant" yellow button.
* `locale`: The language and country identifiers (RFC 3066) to localise the assistant. (eg. language, calendar representation, measurements units, etc.)
* `logging`: A boolean to activate logging and debugging.
* `default_location`: City and country.
* `microphone`: Specifies the microphone connected to enable the auto configuration of the microphone.
  * `identifier`: The identifier of the microphone, currently we support: `respeaker`, `jabra` and none for default configuration.
  * `params`: Additional parameters used in the configuration
* `tts`: Specifies the provider for the text-to-speech
  * `service`: The name of the service, currently we support: `snips` and `google`.
* `mqtt_broker`: Specifies the mqtt broker
  * `hostname`: The hostname of the message server
  * `port`: The port of the message server
* `skills`: Enables and configures all the skills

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