DOSSIER DE PREUVES - ROLE 6 : REDOCKING ET VALIDATION DU PROTOCOLE
Projet FAP / PAAD - Master 1 Sciences pharmacologiques
Auteur : [CHOUIKI Rym Nour] - Date : 19/12/2026

OBJECTIF
Valider le protocole de docking par redocking de la linagliptine
(PDB 6Y0F, chaine A, ligand 356 806). Seuil du cours : RMSD <= 2 A.

RESULTATS (RMSD calcule sur 35 atomes lourds, sans realignement)
Essai 1 (boite 22x22x22 A) : score pose 1 = -10,07 kcal/mol
  RMSD poses 1 / 2 / 3 = 1,871 / 2,536 / 2,939 A
Essai 2 (boite 22x20x22 A) : score pose 1 = -10,05 kcal/mol
  RMSD poses 1 / 2 / 3 = 1,880 / 2,531 / 4,729 A
Boite retenue : 22x20x22 A. Protocole valide, marge faible.

PARAMETRES
Centre de la boite : X 41,99 ; Y -72,89 ; Z 85,15
exhaustiveness 8 ; 9 poses ; graine 12345

OUTILS ET VERSIONS
UCSF Chimera 1.20 (build 42623) ; Open Babel 3.1.0 ;
AutoDock Vina v1.2.7 ; Python 3.14.3

CONTENU
01_structure : structure 6Y0F brute et pose cristallographique de reference
02_preparation : recepteur (Mol2, PDBQT) et ligand (PDBQT)
03_configuration : fichiers de configuration Vina (essais 1, 2, final)
04_resultats_essai1 : logs et poses de l'essai 1
05_resultats_essai2 : log et poses de l'essai 2
06_captures : captures d'ecran datees (superposition, messages RMSD,
  preparation du recepteur, version de Chimera)

NOTES DE TRANSPARENCE
- Les poses de l'essai 1 ont ete ecrasees par l'essai 2, puis regenerees
  avec la meme graine (12345). Le log d'origine de l'essai 1 est intact.
- Les coordonnees de boite du role 5 n'ont pas ete utilisees : elles
  ne sont pas dans le meme repere que le fichier 6Y0F utilise ici.
- Aide d'un assistant IA pour la methode, les commandes et la
  redaction. Les manipulations et les resultats sont ceux de l'etudiant(e).

REPRODUCTION
Dans un dossier contenant les fichiers de 02_preparation et
03_configuration : vina --config role6_conf_final.txt
