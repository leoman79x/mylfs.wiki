This article is intended to give a visual representation of Linux-base OS sound architecture.

                            Kernel
                              |
                              V
                             ALSA
                              |
                              V
                         Sound Servers
                     (PulseAudio,JACK,OSS)
  |                           |                        |
  V                           V                        V
Streaming Cod-Dec       Desktop Sound             Gaming Sound
(GStreamer)                 Events                   (SDL)
(Phonon,KNotify)[KDE]   (libcanberra)[XDG]