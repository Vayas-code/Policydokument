# Policydokument
Välkommen till den centrala dokumentationsportalen för **Hopp & Studs AB:s** nätverks- och Linux-infrastruktur. 

Detta repository utgör grunden för överlämningen från det inhyrda IT-driftteamet till Hopp & Studs AB:s interna IT-avdelning och ledning. Syftet är att säkerställa hög driftsäkerhet, enkel felsökning och en smidig överlämning utan personberoende.

---

## Sammanfattning av upplägget

| Område | Sammanfattning |
| :--- | :--- |
| **Syfte** | Underlätta daglig felsökning och garantera en säker, strukturerad driftöverlämning där Hopp & Studs AB äger all kunskap om sin IT-miljö. |
| **Lagring & Flöde** | Dokumentationen är framtagen i **GitHub** (Markdown) under uppbyggnaden och migreras vid överlämning till företagets **interna GitLab**. |
| **Versionshantering** | Alla ändringar i driftmiljön kräver en beskrivande **commit** (*vad* och *varför*). Större ändringar granskas via **Pull Request / Merge Request** innan merge till `main`. |
| **Säkerhet** | Lösenord och privata nycklar läggs aldrig ut i klartext. Känsliga filer krypteras direkt i Git med **`git-crypt`**. Ledningen har läsrättighet och IT-avdelningen har skrivrättighet. |
| **Överlämning** | Sker formellt via en verifierad checklista som kontrollerar att dokumentationen är uppdaterad, tjänsterna är *up and running* och att kända risker är genomgångna. |

---