An (under construction) list of different platforms suited to different VR Research needs, along with relevant evaluative articles and associated peripherals as relevant. Some platforms will have associated software and hardware. This list will primarily focus on platforms with a precedent for use in research settings.

Compatibility Legend
- :green_circle: [Unity](https://unity.com/)
- :orange_square: [Unreal Engine](https://www.unrealengine.com/en-US)
- :white_large_square: Platform-agnostic/Multiplatform

# Positional Tracking
## ⬜ [SteamVR/OpenVR](https://www.steamvr.com/en/)
SteamVR is a virtual reality platform developed by Valve. It uses the OpenVR API to support a wide range of VR devices, including the HTC Vive, Oculus Rift, and Windows Mixed Reality headsets. SteamVR also includes a set of tools for developers, such as the SteamVR SDK and the SteamVR Input System. Some recent experimental work has shown SteamVR trackers as capable of measuring high quality positional data for research in certain contexts, making it a relatively affordable way to record this data.

### Useful Links & Software
- [SDK Repository](https://github.com/ValveSoftware/openvr) - contains the OpenVR SDK, which is the software development kit for SteamVR. It includes documentation, samples, and other resources to aid SteamVR development.
- [OpenVR Advanced Settings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings) - a third-party tool that allows users to customize various settings and options in SteamVR, such as manipulating the chaperone bounds and tracking universe, or creating settings profiles.
- [Base Station FOV Viewer](https://nono-00.itch.io/base-station-fov-viewer) A Unity app that displays the field of view, direction and range of your SteamVR lighthouses in a 3D environment.

### Evaluative Articles
- [The accuracy and precision of position and orientation tracking in the HTC vive virtual reality system for scientific research (Niehorster et al., 2017)](https://journals.sagepub.com/doi/pdf/10.1177/2041669517708205) - Observed that the SteamVR tracking system has a tilted ground plane (incorrect roll and pitch), and that HMD tracking loss changes the tilt.
- [Static and Dynamic Accuracy and Occlusion Robustness of SteamVR Tracking 2.0 in Multi-Base Station Setups (Kuhlmann de Canaviri et al., 2023)](https://doi.org/10.3390/s23020725) - A tightly controlled evaluation of tracking accuracy and robustness of SteamVR 2.0 with 2 vs. 4 lighthouses. Using 4 lighthouses generally improves positional measurements.
- [Accuracy Investigation of the Pose Determination of a VR System (Bauer et al., 2021)](https://www.mdpi.com/1424-8220/21/5/1622) - An assessment of SteamVR 2.0, showing high reproducibility of measurements but similar (and much larger) systematic errors as in Niehorster et al. (2017). Includes a description of the mechanism by which the HMD communicates with the lighthouses, and why this setup proves problematic at times.
- [Lighthouse Tracking Examined](http://doc-ok.org/?p=1478) - A developer's technical breakdown on lighthouse tracking intricacies.

## 🟢🟧  [Optitrack](https://optitrack.com/)
OptiTrack is a motion capture system that provides high-precision, real-time tracking of objects and people. It uses cameras and infrared markers (passive or active) to track the position and orientation of objects in 3D space. OptiTrack is used in a wide range of applications, including animation, film production, sports training, and research. It is a popular choice for VR research due to its high precision and wide range of tracking options.

## ⬜ [Worldviz-PPT](https://www.worldviz.com/virtual-reality-motion-tracking)
Worldviz-PPT is a VR motion tracking system developed by WorldViz, a company that specializes in VR technology for enterprise and research applications. "Precision Position Tracking" uses active infrared markers and cameras to provide accurate, low-latency tracking of objects and people in 3D space. Worldviz-PPT is often used in research settings, such as cognitive psychology and spatial cognition studies, as it allows for precise measurements and data collection.

## ⬜ [VRPN](https://github.com/vrpn/vrpn/wiki)
VRPN is a middleware library that allows for the tracking of VR devices and other peripheral devices over a network. It was designed to allow for the use of multiple different tracking systems and devices in a single VR application, and to allow for the tracking data to be shared between multiple applications and computers. It supports a wide range of tracking devices and protocols, including OptiTrack, Worldviz-PPT, and many other motion capture systems.

### Useful Links
- 🟢 [UVRPN](https://github.com/hendrik-schulte/UVRPN) - A plugin that implements VRPN-based trackers and controllers in Unity.

# Hand Tracking
## [Ultraleap (formerly Leap Motion)](https://www.ultraleap.com/)

# Eye Tracking
## [Vive Pro Eyes](https://www.vive.com/us/product/vive-pro-eye/overview/)
### Evaluative Articles
- [Eye tracking in virtual reality: Vive pro eye spatial accuracy, precision, and calibration reliability (Schuetz & Fiehler, 2022](https://doi.org/10.16910/jemr.15.3.3)

