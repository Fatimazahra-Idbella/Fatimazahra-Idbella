# Où mettre tes GIFs / vidéos

Dépose ici tes fichiers (idéalement < 5 Mo chacun) :

| Fichier            | Suggestion                                   |
|--------------------|----------------------------------------------|
| astronomie.gif     | nébuleuse, étoiles, timelapse du ciel        |
| f1.gif             | Max Verstappen / Red Bull / Ferrari          |
| ufc.gif            | Islam Makhachev                              |
| moto.gif           | Kawasaki                                     |
| porsche.gif        | Porsche 911 GT3 RS                           |
| echecs.gif         | partie d'échecs animée                       |
| gaming.gif         | ton jeu préféré                              |
| fitness.gif        | musculation                                  |

## Comment convertir une vidéo MP4 en GIF léger
    ffmpeg -i video.mp4 -vf "fps=15,scale=480:-1:flags=lanczos" -loop 0 f1.gif
(ou ezgif.com en ligne). Pour une vidéo plus longue : glisse le .mp4 dans l'éditeur
d'un issue GitHub, copie l'URL générée et colle-la seule sur une ligne du README.
Ensuite, dans le README, décommente le bloc « Galerie » et ajuste les noms.
