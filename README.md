# AB Assist Bridge

Relie Ableton Live (Windows) à l'app AB Assist sur iPad et iPhone, en Wi-Fi local.

**[Télécharger AB-Assist-Setup.exe](https://github.com/jptn-amastarr/ab-assist-bridge/releases/latest/download/AB-Assist-Setup.exe)** (35 Mo, Windows 10 ou 11, 64 bits)

1. Double-clique le fichier, puis **Installer**. Si Windows affiche « Windows a protégé votre ordinateur » : « Informations complémentaires », puis « Exécuter quand même ». Le programme n'est pas signé.
2. Ferme et rouvre Ableton Live.
3. Dans Live : Réglages > Link, Tempo & MIDI > Surface de contrôle, choisis **AbletonOSC**.
4. Ouvre **AB Assist Bridge** depuis le Bureau. Si Windows demande l'accès au réseau, autorise-le.

Contient [AbletonOSC](https://github.com/ideoforms/AbletonOSC) (licence MIT) et [Node.js](https://github.com/nodejs/node/blob/main/LICENSE). AB Assist n'est pas affilié à Ableton.

---

# JPTN Studio

La régie du culte pour Windows : musique, paroles, Bible, écrans.

**[Télécharger JPTN-Studio-Setup.exe](https://github.com/jptn-amastarr/ab-assist-bridge/releases/latest/download/JPTN-Studio-Setup.exe)** (820 Mo, version 0.7.0 avec Bible Assist, Windows 10 ou 11, 64 bits, 2 Go libres)

1. Double-clique le fichier, puis **Installer**. Si Windows affiche « Windows a protégé votre ordinateur » : « Informations complémentaires », puis « Exécuter quand même ». Le programme n'est pas signé.
2. Si Windows demande l'accès au réseau, autorise-le : sans ça, les iPad et iPhone ne trouvent pas la régie.

L'installation marche sans Internet. Déjà installé ? Relance ce fichier pour mettre à jour : les chants et les réglages restent.

**Bible Assist** écoute le micro choisi et propose les versets cités. Rien ne s'affiche sans votre accord, aucun son n'est enregistré. C'est une première version : essayez-la sans public, avec votre carte son, avant un culte.

Contient [Electron](https://github.com/electron/electron), [AbletonOSC](https://github.com/ideoforms/AbletonOSC), [faster-whisper](https://github.com/SYSTRAN/faster-whisper), les modèles [Whisper](https://github.com/openai/whisper) et [multilingual-e5](https://huggingface.co/intfloat/multilingual-e5-small) (licences MIT), et [Python](https://docs.python.org/3/license.html).
