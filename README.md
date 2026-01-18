# File Handling Checkpoint

## 🎯 Objectif
Ce projet démontre l'utilisation des fonctions de base de Python pour manipuler des fichiers :
- Lecture et écriture de fichiers texte
- Ajout de contenu (append)
- Suppression de fichiers
- Lecture de fichiers CSV avec NumPy
- Lecture/écriture de fichiers JSON

## 📂 Dataset
Le dataset utilisé est **Loan_prediction_dataset.csv**, fourni par la plateforme.  
Il contient des informations sur les demandes de prêt, dont la colonne **LoanAmount** utilisée pour l'analyse statistique.

## ⚙️ Étapes réalisées
1. **Importation des librairies**
   ```python
   import numpy as np
   import json
   import os
