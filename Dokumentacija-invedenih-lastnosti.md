Tukaj imamo dokumentacijo nekaterih ključnih lastnosti aplikacije. Opisane so lastnosti in njihova implementacija.

## 1) Uporabniki

V spletni storitvi imamo implementirano registracijo (**/login**) in prijavo (**/register**) uporabnikov, na spletnem vmesniku pa imamo implementirana vmesnika za prijavo iz registracijo.

![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/91bbcfbd-a8ea-44de-9d95-cf4d2dc3ebfe)
![image](https://github.com/feri-segmentation-fault/docs/assets/112256554/ffae4196-8c99-4e0d-b9f0-1d807b33fce0)

Za implementacijo smo uporabili **bcrypt** in **JWT žetone**.

Ko se uporabnik registrira, njegovo geslo zašifriramo shranimo v podatkovno bazo. Ko se prijavi, pravilnost prijave preverimo s funkcijo **bcrypt.compare**. Tako dosežemo, da so gesla zašifrirana.

Ko se uporabnik prijavi, se ustvari JWT žeton. Ta se pošlje nazaj odjemalcu preko cookies in ob vsaki nadaljni akciji uporabnika se uporabi njegov JWT žeton. V ta žeton pa shranimo udi podatek o tem, ali je uporabnik administrator. Če ni, potem mu ne dovolimo, da izvaja akcije, ki spreminjajo naše podatke (POST/UPDATE/DELETE).