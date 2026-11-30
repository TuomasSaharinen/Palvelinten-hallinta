X) Lue ja Tiivistä
Chacon and Straub 2014: Pro Git, 2ed: 1.3 Getting Started - What is Git?
  - Git tallentaa jokaisessa commitissa tilannevedoksen kakista tiedostoista pelkkien erojen sijaan.
  - Koko projektin historia on omalla koneella
  - Kolme tilaa, muokattu, merkitty seuraavaan kommittiin tai tallennettu

Gitin käyttö on lähinnä 'git add --all && git commit; git pull && git push'
  - gi add --all lisää kaikki hakemiston muutokset odottamaan committia
  - && ja operaattori
  - git commit tallentaa tilannevedokseksi
  - ; komento erotin, suorittaa seuraavan komennon aina riipuumatta edellisen komennon tuloksesta
  - git pull ja push : pull hakee uudet muutokset ja push lähettää muutokset

A) Online
Loin uuden repositoryn githubiin

<img width="695" height="443" alt="image" src="https://github.com/user-attachments/assets/b398e0ff-2eb2-4077-8e2a-c2ac5c45da42" />

Lisäsin README.md kansion ja valitsin GNU General Public License v3.0 lisenssin

B) Dolly
Aloitin kopiomalla SSH osoitteen githubista ja sen jälkeen kloonasin sen (git clone ...)

<img width="483" height="83" alt="image" src="https://github.com/user-attachments/assets/96203ccd-f189-421d-b319-d50233ebce96" />

Tein micro editorilla README.md kansioon muutoksen "tämä muutos tehty linuxilla!"

<img width="370" height="299" alt="image" src="https://github.com/user-attachments/assets/c68f4578-96ab-44ec-9b32-2041893a9942" />

Sen jälkeen suoritin tarvittavat komennot "git add . git commit git push"

<img width="339" height="211" alt="image" src="https://github.com/user-attachments/assets/a978eb05-b607-4716-843e-0a3ff2e86969" />

Lopuksi tarkistin githubista että muutos näkyy README kansiossa

C) DOH!
Tein README kansioon virheellisen muutoksen

<img width="364" height="202" alt="image" src="https://github.com/user-attachments/assets/577b0d24-3e21-44eb-80a9-4c03091a914e" />

Sitten poistin muutoksen git reset --hard komennolla

<img width="337" height="128" alt="image" src="https://github.com/user-attachments/assets/11efad29-029c-4ee1-b37a-21fc243d3e6c" />

Lopuksi tarkistin muutokset git status ja cat komennoilla


D) Tukki
Varastoni loki tiedot sain tarkasteluun git log --patch komennolla

<img width="478" height="310" alt="image" src="https://github.com/user-attachments/assets/fe975941-d843-49a3-b088-7a1f830b9018" />

Lokista näkee että README.md tiedostoon lisäsin tyhjän rivin sekä "tämä muutos tehty linuxilla!". Ne ovat merkitty vihreällä + merkillä
Initial commit oli kun varastoon luotiin licenssi tiedosto.


Vaihdoin käyttäjänimeni ja spostini oikeiksi komennoilla (git config --global user.name ja user.email)

<img width="239" height="20" alt="image" src="https://github.com/user-attachments/assets/9049cf29-92b3-4ef6-a877-5d8c496e03fe" />


E) Gitanbile
Alustin ansiblelle git varaston ja tallensin nykyiset tiedostot ja committasin

<img width="434" height="318" alt="image" src="https://github.com/user-attachments/assets/85723762-b312-4066-bd6a-b9ddb2e303fa" />

Tein muutoksen caddyn vastaustekstiin jonka jälkeen ajoin playbookin muutoksen testaamiseksi ja tarkistin myös curl komennolla

<img width="578" height="262" alt="image" src="https://github.com/user-attachments/assets/2a0a828a-ee13-4c79-92f6-4f8ed0f0824a" />

<img width="443" height="138" alt="image" src="https://github.com/user-attachments/assets/3c5cea31-75a3-4e95-9044-d0dd1edea3be" />

Ja sitten muutokset näkyvät lokissa

<img width="356" height="122" alt="image" src="https://github.com/user-attachments/assets/cfce60cc-cf22-4c31-844a-bfec54042fa4" />




