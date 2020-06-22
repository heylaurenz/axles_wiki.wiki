## BMW Existing Gesture Recognition

- Gesture Recognition exists
- Major gestures, change songs, read texts etc.
- volume feel, hand swipe, come at me
- Issues:
    - lots of hand movement when driving and talking → messes with shit on accident
    - Audi, Volkswagen, Subaru. → test drive/ dealership
    - What technology are they using ?

Ideas: 

- different fingers for different things
- Micro gestures for turn signals and window opening
- Eye movement: safety feature → eyes off the road, drowsiness
- Read head movements/ or gestures to do normal tasks
- touch sensor on steering wheel, pressure sensor
    - squeeze to signal???
- eye movement→ what you want the car to do based on natural movement and action
- voice activation?
- using gaze/gestures to interact with a screen behind wheel or on dashboard instead of shitty touchscreen
- [volvo is doing gaze detection for drowsy/drunk driving](https://www.theverge.com/2019/3/20/18274235/volvo-driver-monitoring-camera-drunk-distracted-driving)
- relevant links:

[https://www.avnet.com/wps/portal/us/resources/article/gesture-recognition-proximity-sensors-drive-advances-auto-infotainment/](https://www.avnet.com/wps/portal/us/resources/article/gesture-recognition-proximity-sensors-drive-advances-auto-infotainment/)

[https://www.motor1.com/features/179203/six-cars-with-gesture-control/](https://www.motor1.com/features/179203/six-cars-with-gesture-control/)

[https://driving.ca/auto-news/news/how-it-works-bmw-gesture-control](https://driving.ca/auto-news/news/how-it-works-bmw-gesture-control)

## Radar Technologies (e.g. Soli)

## [Soli Background](https://www.theverge.com/2019/10/15/20908083/google-pixel-4-project-soli-radar-motion-sense-explainer)

- [chip built by german company "Infineon Technologies"](https://www.infineon.com/dgdl/Infineon-Radar+-+precise+motion+sensing-PI-v01_00-EN.pdf?fileId=5546d46257fa4a9c015805d6f42458cf)
- three interactions
    1. presence: on when user is nearby
    2. reach: looks for user reaching to phone 
    3. gestures (two): wave to dismiss call/snooze alarm + swipe left/right on songs
- reasons to prefer radar to camera
    1. less power than camera
    2. cant identify people
    3.  works through fabric
    4. don't use light spectrum —> work better in poor light
    5. bonus: temperature insensitive compared to PIR (infrared sensor)
- limitations:
    - very early stage
    - limited use cases w current state of tech
    - existing radar detector technologies are **available on the hardware level, but not the software level**. so without google soli, we would have to be implementing our own motion sensing. no bueno right?