La drogue fonctionne pas comme partout ici.
Il faut changer les coordonnée dans "VK_interiors/config.lua" 
Enfait pour faire simple vous avez des bâtiments spéciaux accessible que via un point de TP ( qui ne s'affiche que quand nous sommes dessus ) 
La récolte/Traitement ce trouve au même endroit ( sauf pour l'opium ) et après il y a la vente dans le esx_drugs habituel. du coup il faut juste changer la position du point de TP par exemple ici 

`[12] = {id = 12, x = 1066.126, y = -3183.558, z = -39.164, h = 267.343, name = "Entrer", destination = {13}},
  [13] = {id = 13, x = -956.500, y = -1433.628, z = 7.6791, h = 71.974, name = "Sortir", destination = {12}},`