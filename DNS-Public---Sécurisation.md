# Sécurisation
## Risques et Solutions
### DNS Spoofing
Le DNS Spoofing est une attaque de typê "Man in the Middle" ou bien "MitM". Comme le type l'indique, lors de cette attaque le pirate se place entre le client et le serveur. De cette façon il fait croire au client que c'est le serveur DNS qui répond alors que en réalité c'est le pirate qui tente de rédireger le client vers, par exemple, son serveur. Grâce à cette attaque, le pirate à la possibilité de récupérer des informations personelles du client tels que des mots de passes. Le pirate pourrait également espionner la communication entre le client et le serveur.
<br><br>
**Solutions**<br><br>
Différentes solutions se présentent contre le DNS spoofing. Certains de ces solutions sont simplement sécuriser l'accès au réseau du client ou le cryptage de l'échange des informations à l'aide d'HTTPS. Néanmoins, pour éviter le DNS Spoofing au niveau du serveur DNS même les prochaines solutions se présentent : 
* Sécuriser le serveur sur lequelle se trouve le logiciel DNS.
* Garder le serveur DNS à jour à l'aide de mises à jour régulières.
* Activer le DNSSEC, une signature électronique qui affirme l'authenticité des réponses DNS.

### DDOS
Une attaque DDos ("Distributed Denial of Service") est une attaque facile à mettre en oeuvre et de ce fait très populaire. L'attaque consiste à hacker plusieurs orinateurs/serveurs sans que le propiétaire le remarque. Ces ordinateurs et serveurs piratés sont apellés des appareils "Zombies". Lorsque le pirate le souhaite, il peut ordonner à tous les appareils Zombies qu'il a piraté d'envoyer des milliers de requêtes successives à un appareil en particulier. Le but est alors d'envoyer tellemnt de requêtes que le serveur cible crash ou s'arrête puisqu'il n'est plus capable de traiter toutes les requêtes.
<br><br>
**Solutions**
<br><br>
Empêcher le serveur DNS à repondre à des requêtes récursives. De cette façon le serveur répondra que aux requêtes concernant la zone pour laquelle il a autorité. Ceci réduit les chances d'être victime d'une attaque DDOS.

## Sources
* https://geekflare.com/dns-security-test/
* https://www.internetsociety.org/resources/deploy360/2012/step-by-step-how-to-use-a-dnssec-ds-record-to-link-a-registar-to-a-dns-hosting-provider-4/
