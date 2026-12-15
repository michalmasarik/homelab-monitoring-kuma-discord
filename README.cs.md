[English](README.md) | **Česky**

# Monitoring domácí laboratoře: Uptime Kuma + Discord

Odlehčené řešení monitoringu a upozornění pro domácí servery. **Uptime Kuma** hlídá služby, **Discord** je cíl notifikací a přehledná struktura kanálů odděluje běžné informace od věcí, které vyžadují člověka.

## Princip

- Jeden monitorovací kontejner provozuje Uptime Kuma a hlídá služby, kontejnery a klíčové endpointy (HTTP kontroly, porty, zdravotní endpointy).
- Upozornění chodí na soukromý Discord server přes **webhooky**.
- **Jeden kanál na jeden typ upozornění**, aby se důležité věci neztratily v šumu.
- Vybrané monitory mohou spustit **bezpečnou samoléčbu** (viz související projekt kuma-n8n-proxmox-selfheal).

```
služby / kontejnery ──► Uptime Kuma ──► Discord webhooky ──► kanály podle typu
                              │                              (info, kritické, ...)
                              └─ webhook ──► n8n ──► jeden bezpečný restart ──► výsledek zpět na Discord
```

## Struktura kanálů

| Typ kanálu | Obsah | Reakce |
|---|---|---|
| Kritické / dostupnost | služba nejede, samoléčba selhala | řešit hned |
| Info / automatizace | samoléčba uspěla, výsledky běžné automatizace | přečíst později |
| Kanály jednotlivých služeb | hlášení komponent (CA, proxy, zálohy) | podívat se, když něco nesedí |
| Dokumentace | commity do repozitáře s dokumentací | bez reakce |

Každý kanál má **vlastní webhook**, takže se dají řídit oprávnění i šum po kanálech a uniklý webhook postihne jen jeden kanál.

## Zásady

- **Upozorňuj na to, co člověk umí řešit.** Ostatní je info zpráva, nebo se vůbec neposílá.
- **Monitoruj z pohledu uživatele**, například HTTPS jméno, které lidé skutečně používají, ne jen proces.
- **Opakování před poplachem** (například 3 neúspěšné kontroly po 30 s), aby poplach neblikal.
- **Eskaluj, nesmyčkuj.** Automat udělá nejvýš jeden pokus na službu za hodinu, potom jde kritický alert člověku.
- **Údržba musí jít.** Štítek údržby na kontejneru nebo režim údržby v Kumě automat při práci umlčí.
- **Tajné údaje mimo git.** Webhook URL jsou jen ve službách a v nastavení notifikací.

## Lokální kontroly vedle Kumy

Služby mohou hlásit i samy:

- hooky systemd `OnFailure` pošlou zprávu, když jednotka selže a při startu,
- denní časovač kontroluje platnost certifikátů, zdraví a využití disku (práh 85 %) a výsledek odešle.

## Zálohy

- Noční snapshotové zálohy kontejnerů na síťové úložiště s rotací (denní, týdenní, měsíční).
- Noční export konfigurace (hypervizor, kontejnery, proxy, CA, monitoring) do soukromého git repozitáře bez tajných údajů, takže změny jsou vidět jako commity.

## Postup nasazení

1. Vytvoř Discord server, kanály podle typu upozornění a jeden webhook na kanál.
2. Spusť Uptime Kuma ve vlastním kontejneru, přidej monitory (HTTP, TCP, zdravotní endpointy) s rozumnými intervaly a opakováním.
3. Přidej Discord notifikace a připoj je ke správným monitorům.
4. Volitelně přidej notifikaci Webhook s tajnou hlavičkou pro samoléčbu.
5. Přidej lokální kontroly (hooky systemd, denní časovače) na kritické kontejnery.
6. Otestuj každou cestu: zastav službu, rozbij ji natrvalo a ověř, že každá skončí ve správném kanálu.

## Bezpečnost

V repozitáři nejsou žádné adresy, tokeny, webhook URL ani názvy serverů.
