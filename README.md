TryHackMe --- Confidential
Présentation
Compte rendu pédagogique de résolution du room Confidential de
TryHackMe, orienté Digital Forensics / PDF Forensics.
Objectif
Examiner le fichier Repdf.pdf, vérifier son format à partir de sa
signature, puis documenter l'image extraite contenant un QR Code.
Environnement et fichier
- Environnement : machine de laboratoire TryHackMe sous Ubuntu
- Répertoire : /home/ubuntu/confidential
- Fichier examiné : Repdf.pdf
Étapes documentées
1. Identification du fichier
Le listing du répertoire affiche Repdf.pdf.

Une première tentative avec document.pdf échoue car ce nom de fichier
n'existe pas dans le répertoire. La commande corrigée est :
xxd -l 32 Repdf.pdf
La sortie commence par %PDF-1.5, ce qui identifie le fichier comme un
PDF version 1.5.
2. Image extraite
La deuxième capture montre extracted_image-000.png : - Format : PNG -
Dimensions : 850 × 1100 pixels - Taille affichée : 73,2 kB - Contenu :
page « CONFIDENTIAL », référence Case[133713] et QR Code.
3. Résultat
Selon le résultat communiqué après scan du QR Code, le flag obtenu est :
flag{e08e6ce2f077a1b420cfd4a5d1a57a8d}
Captures de preuve
Le rapport PDF associé contient les deux captures : 1. Identification de
Repdf.pdf et vérification de la signature. 2. Visualisation de
extracted_image-000.png et du QR Code.
Conclusion
Le fichier a été identifié comme un PDF version 1.5. L'image extraite
présente un QR Code dont le scan a fourni le flag du room. Le room
Confidential est déclaré terminé.
Limites
Le rapport ne prétend pas documenter les commandes d'extraction ou
l'outil de scan du QR Code, car ces éléments ne sont pas visibles dans
les captures fournies. Aucun hash des fichiers n'a été communiqué.
