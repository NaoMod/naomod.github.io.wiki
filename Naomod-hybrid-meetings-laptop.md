## Description

An old reconfigured HP laptop is available to manage video and audio during hybrid meetings. In particular, it can be connected to Zoom with the team's Jabra hardware (camera + microphone).

The laptop's system is configured in the following way:

- The operating system is a [Fedora linux](https://getfedora.org/)
- There is only one account `naomod` with the password `naomod`
- At startup, a script is launched in a terminal to make sure the webcam is always well configured for a wide angle − **this window should not be closed**
- Wifi is configured to connect to _eduroam_, using Erwan's university credentials
- Interesting installed applications are:
  - **Firefox**, which has two bookmarked pages: the team zoom meeting join link, and the permanents zoom meeting join link
  - **Zoom**, which is not configured with any account
  - **Ferdi**, which is connected to **Fleep** using a dedicated account called _naomodfleep_ (whose email address is an alias of Erwan's LS2N address: `erwan.bousse+naomodfleep@ls2n.fr`)


## Common problems and solutions

> The camera output is completely black.

Try unplugging/replugging the camera, and restart Zoom.

> The wifi does not connect.

Go into system parameters, then disable/enable Wifi.

## Roadmap

- Make the execution of the "wide angle" script transparent, instead having this ugly persistent console
- Switch the system to English instead of French
- Check that bluetooth works well with the Jabras