<h1>Bienvenue sur le wiki DLL-Engineering-x86_64-Windows</h1>
<br>
<h2>fonctionnement de dll_service.dll :</h2>
<br>
dll_service.dll est écrit en asm x86_64 et compiler pour Windows<br>
Une partie du code reprend les fonctions de test_table.asm pour la création de structure qui peuvent être exportés ou lues avec un appel à une dll compilé compatible format x64 Windows.<br>
Le reste du code reprend en partie les dlls de frc_service.dll mais avec une infinité (limité à la stack) d'argument possible.
<br>
<h2>Fonctions :</h2>
<strong>Partie appel de dll :</strong>
<ul>
  <li>(multiple) <strong>dll_service</strong>(char* dll_command) :</li>
  <ul>
    <li>Appel une dll définit par dll_command et renvoie le type de résultat demander en fonction de la compatibilité, voir arguments.</li>
    <li>Le HMODULE de la dll est détaché à la fin, faire attention au type de retour voulu pour qu'il reste valide si la dll n'est pas garantie chargé.</li>
  </ul>
  <li>(multiple) <strong>dll_service_mem</strong>(char* dll_command) :</li>
  <ul>
    <li>Appel une dll définit par dll_command et renvoie le type de résultat demander en fonction de la compatibilité, voir arguments.</li>
    <li>Le HMODULE de la dll est conservé à la fin, ne pas oublié de faire <strong>free_dll_mem</strong> pour libérer toutes les dlls.</li>
  </ul>
  <li>(void) <strong>free_dll_mem</strong>(void) :</li>
  <ul>
    <li>libère les HMODULE de dll si existe.</li>
  </ul>
  <li>(multiple) <strong>dll_return</strong>(char* type) :</li>
  <ul>
    <li>Une mémoire globale est réservé pour les retours de types et peut être récupérer en fournissant le type de retour, attention SINGLETHREAD.</li>
  </ul>
  <li>(*)<strong>return_addr_buffer</strong> :</li>
  <ul>
    <li>Contient la valeur RAX retour exacte de la dll, attention SINGLETHREAD.</li>
  </ul>
</ul>
<strong>Partie structure :</strong>
<ul>
  <li>(void)<strong>init_table_global</strong>(int mode) :</li>
  <ul>
    <li>Pour initialiser les tableaux contenant les structures, permet également de libérer la mémoire à la fin.</li>
    <li>Avec mode = 0 l'option champs DWORD de max padding est désactivé. Cela permet de faire des économies de mémoire mais ne permet pas de modifier des structures sans tout cassé sauf si toutes les structures utilise pack=1.</li>
    <li>Avec mode != 0 l'option champs DWORD de max padding est activé. Cela permet de modifer n'importe quel structure mais prend plsu de place en mémoire.</li>
  </ul>
  <li>(addr)<strong>create_table</strong>(char *type_valueX) :</li>
  <ul>
    <li>Créer une structure au format et au valeurs définit dans type_valueX. Renvoie une adresse à conserver ou NULL si erreur.</li>
  </ul>
  <li>(addr)<strong>append_table</strong>(addr table,char *type_valueX) :</li>
  <ul>
    <li>Ajouter à une structure existante au format et au valeurs définit dans type_valueX. Renvoie une adresse à conserver ou NULL si erreur (pas forcément la même que create_table si la place mémoire est insuffisante).</li>
  </ul>
  <li>(unsigned long long)<strong>edit_table</strong>(addr table, unsigned int case_number, char *type_value, unsigned long long pack_value) :</li>
  <ul>
    <li>Modifie la case du numéro fournit (commence à 1 pour première case), qui doit être du type précédent ou de même taille en mémoire, la structure doit avoir l'alignement pack_value (ou 0 si automatique conforme x64).</li>
    <li>Renvoie 0 si erreur ou 1 si ok.</li>
  </ul>
  <li>(multiple)<strong>read_table</strong>(addr table, unsigned int case_number, char *type, unsigned long long pack_value, unsigned long long *size_response) :</li>
  <ul>
    <li>Le fonctionnement est similaire à <strong>edit_table</strong>. Il renvoie le contenu de la case sans modifier et renvoie un ptr de la taille de la case ou 0 si erreur.</li>
  </ul>
  <li>(addr)<strong>move_struct_in_equal_table</strong>(addr table, addr struct, unsigned long long optional_struct_size) :</li>
  <ul>
    <li>Déplace dans la table la structure fournit. Si optional_struct_size est 0, elle copie sans vérification. Sinon la taille peut être plus grande et la fonction peut ignorer le padding de début si l'on a utiliser <strong>read_table</strong> pour récupérer une structure interne, fournir cette taille.</li>
  </ul>
  <li>(addr)<strong>move_return_struct_in_equal_table</strong>(addr table, addr struct) :</li>
  <ul>
    <li>La structure fournit n'est pas forcément un pointeur de structure, ça peut être la structure elle même en fonction de ça taille.</li>
    <li>Cette fonction est prévu pour le retour d'une fonction dll qui renvoie une structure, pas un pointeur de structure.</li>
  </ul>
  <li>(addr)<strong>get_struct_from_table</strong>(addr table) :</li>
  <ul>
    <li>Renvoie l'adresse de la structure dans la table sans alignement ni allocation garantie !</li>
  </ul>
  <li>(addr)<strong>get_struct_from_table_alloc</strong>(addr table) :</li>
  <ul>
    <li>Renvoie l'adresse de la structure avec allocation potentiel et alignement garantie.</li>
    <li>Doit être libérer à la fin avec <strong>free_struct_from_table_alloc</strong>.</li>
  </ul>
  <li>(void)<strong>free_struct_from_table_alloc</strong>(addr struct) :</li>
  <ul>
    <li>Libère la structure fournit par <strong>get_struct_from_table_alloc</strong> si besoin.</li>
  </ul>
</ul>

