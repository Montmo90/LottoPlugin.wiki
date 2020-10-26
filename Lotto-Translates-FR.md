Pour utiliser la traduction française il faut remplacer tout le contenu du fichier ``LottoTranslates.xml`` par le contenu suivant.

Ensuite vous pouvez utiliser le commande ``!lotto reload`` pour recharger les fichiers.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Translates xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <General>
    <TranslateStruct id="lotto" value="Lotto" />
    <TranslateStruct id="draw" value="Le résultat du tirage est le {0}" />
    <TranslateStruct id="dontWin" value="Il n'y a pas de gagnant !" />
    <TranslateStruct id="win" value="Le gagant est {0}" />
    <TranslateStruct id="next" value="Prochaine tirage est le {0}, pour un montant de {1:N0} SC" />
    <TranslateStruct id="stats" value="Il y a eu {0} tirage du lotto avec {1} gagnant(s)" />
    <TranslateStruct id="changed" value="La valeur est modifiée !" />
    <TranslateStruct id="sunday" value="Dimanche" />
    <TranslateStruct id="monday" value="Lundi" />
    <TranslateStruct id="tuesday" value="Mardi" />
    <TranslateStruct id="wednesday" value="Mercredi" />
    <TranslateStruct id="thursday" value="Jeudi" />
    <TranslateStruct id="friday" value="Vendredi" />
    <TranslateStruct id="saturday" value="Samedi" />
  </General>
  <Help>
    <TranslateStruct id="title" value="Commandes du lotto" />
    <TranslateStruct id="info" value="&gt; !lotto info - Voir les informations" />
    <TranslateStruct id="play" value="&gt; !lotto play &lt;number&gt; - Vous permet de jouer au lotto avec un numéro" />
    <TranslateStruct id="recove" value="&gt; !lotto recove - Vous permet de récupérer votre gain" />
    <TranslateStruct id="settings" value="Réglages:" />
    <TranslateStruct id="config" value="&gt; !lotto config - Affiche la configuration" />
    <TranslateStruct id="open" value="&gt; !lotto open &lt;bool&gt; - Ouvre ou ferme le lotto" />
    <TranslateStruct id="number" value="&gt; !lotto number max &lt;number&gt; - Change le nombre maximum de l'intervale que le joueur peut jouer" />
    <TranslateStruct id="ticket" value="Ticket:" />
    <TranslateStruct id="prix" value="&gt; !lotto ticket prix &lt;number&gt; - Change le prix du ticket" />
    <TranslateStruct id="multiple" value="&gt; !lotto ticket multiple &lt;bool&gt; - Les joueurs peuvent participé au lotto plusieurs fois" />
    <TranslateStruct id="gain" value="Gain:" />
    <TranslateStruct id="gainNumber" value="&gt; !lotto gain &lt;number&gt; - Ajoute ce gain à la cagnotte après chaque tirage du lotto qu'il soit gagné ou perdu" />
    <TranslateStruct id="max" value="&gt; !lotto gain max &lt;number&gt; - Modifie la cagnotte maximal pouvant être gagné" />
    <TranslateStruct id="cumulate" value="&gt; !lotto gain cumulate &lt;bool&gt; - Ajoute le gain à la cagnottes après chaque tirage" />
    <TranslateStruct id="add" value="&gt; !lotto gain add &lt;number&gt; - Ajoute le montant à la cagnotte du lotto" />
    <TranslateStruct id="remove" value="&gt; !lotto gain remove &lt;number&gt; - Retire le montant à la cagnotte du lotto" />
    <TranslateStruct id="partage" value="&gt; !lotto gain partage &lt;bool&gt; - Partage la cagnotte entre les gagnants ou donne la même cagnotte à chaque gagnant" />
    <TranslateStruct id="draw" value="Tirage:" />
    <TranslateStruct id="start" value="&gt; !lotto draw start - Effectue un tirage manuel du lotto" />
    <TranslateStruct id="startNumber" value="&gt; !lotto draw start &lt;number&gt; - Effectue un tirage manuel du lotto avec un chiffre choisi" />
    <TranslateStruct id="auto" value="&gt; !lotto draw auto &lt;bool&gt; - Active ou désactive le tirage automatique du lotto" />
    <TranslateStruct id="days" value="&gt; !lotto draw days &lt;b&gt; &lt;b&gt; &lt;b&gt; &lt;b&gt; &lt;b&gt; &lt;b&gt; &lt;b&gt; - Modifier le tirage automatique du jour (Dimanche / Lundi / Mardi / Mercredi / Jeudi / Vendredi / Samedi)" />
    <TranslateStruct id="hour" value="&gt; !lotto draw hour &lt;HH:mm&gt; - Défini l'heure du tirage du lotto (ex: 06:00pm ou 18:00)" />
    <TranslateStruct id="save" value="&gt; !lotto save - Enregistre tous les fichiers du mod" />
    <TranslateStruct id="reload" value="&gt; !lotto reload - Recharge tous les fichiers du mod" />
  </Help>
  <Info>
    <TranslateStruct id="title" value="Lotto Information" />
    <TranslateStruct id="open" value="Le lotto est ouvert" />
    <TranslateStruct id="close" value="Le lotto est fermé" />
    <TranslateStruct id="next" value="Le prochain tirage est le {0}" />
    <TranslateStruct id="play" value="Vous avez déjà joué au lotto avec le numéro {0}" />
    <TranslateStruct id="dont" value="Vous n'avez pas encore joué au lotto" />
    <TranslateStruct id="prix" value="Le prix du ticket est de {0:N0} SC" />
    <TranslateStruct id="multiple" value="Vous pouvez acheter plusieurs ticket" />
    <TranslateStruct id="dontMultiple" value="Vous pouvez acheter qu'un seul ticket" />
    <TranslateStruct id="number" value="Le chiffre pouvant être joué est entre 0 et {0}" />
    <TranslateStruct id="gain" value="Le cagnotte du lotto est de {0:N0} SC" />
    <TranslateStruct id="dontRecove" value="Vous n'avez pas de gain à récupérer" />
    <TranslateStruct id="recove" value="Vous avez {0} gain à récupérer pour un montant total de {1:N0} SC" />
  </Info>
  <Config>
    <TranslateStruct id="title" value="Configuration du lotto" />
    <TranslateStruct id="open" value="&gt; Le lotto est ouvert : {0}" />
    <TranslateStruct id="max" value="&gt; Le nombre maximum que le joueur peut jouer : {0}" />
    <TranslateStruct id="prix" value="&gt; Le prix du billet : {0:N0} SC" />
    <TranslateStruct id="multiple" value="&gt; Les joueurs peuvent participé au lotto plusieurs fois : {0}" />
    <TranslateStruct id="gainTotal" value="&gt; Le montant de la cagnotte : {0:N0} SC" />
    <TranslateStruct id="gain" value="&gt; Le gain ajouté après chaque tirage du lotto : {0:N0} SC" />
    <TranslateStruct id="maxi" value="&gt; Le montant maximum de la cagnotte du lotto : {0:N0} SC" />
    <TranslateStruct id="cumulate" value="&gt; Le gain est ajouté à la cagnotte tant que le lotto n'est pas gagné : {0}" />
    <TranslateStruct id="partage" value="&gt; La cagnotte est partagée entre les gagnants : {0}" />
    <TranslateStruct id="auto" value="&gt; Le tirage est automatique : {0}" />
    <TranslateStruct id="days" value="&gt; Les jours du tirage au sort automatique {0}{1}{2}{3}{4}{5}{6}" />
    <TranslateStruct id="hour" value="&gt; L'heure du tirage : {0}" />
    <TranslateStruct id="next" value="&gt; Tirage suivant : {0}" />
  </Config>
  <Respond>
    <TranslateStruct id="dontPlay" value="Vous ne pouvez pas jouer au lotto car il est fermé" />
    <TranslateStruct id="money" value="Vous n'avez pas assez d'argent" />
    <TranslateStruct id="thank" value="Merci, vous venez de jouer au lotto" />
    <TranslateStruct id="recove" value="Vous venez de récupérer votre gain de : {0:N0} SC" />
    <TranslateStruct id="add" value="Erreur : La valeur à ajouter dépasse le montant maximum de la cagnotte" />
    <TranslateStruct id="remove" value="Erreur : Valeur à supprimer est trop élevée, la cagnotte ne peut pas être négative" />
    <TranslateStruct id="days" value="Erreur : Au moins un jour doit être vrai (true)" />
    <TranslateStruct id="auto" value="Avertissement : Le tirage automatique est désactivé" />
    <TranslateStruct id="hour" value="Erreur : Le format de l'heure n'est pas compatible. Veuillez utiliser le format 06:00pm ou 18:00" />
    <TranslateStruct id="save" value="Tous les fichiers sont enregistrés !" />
    <TranslateStruct id="reload" value="Tous les fichiers sont rechargés !" />
  </Respond>
</Translates>
```