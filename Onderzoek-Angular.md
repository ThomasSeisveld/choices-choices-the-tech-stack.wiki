
# Onderzoek Angular

## Overzicht

**Angular** is een platform en framework voor het bouwen van client-side applicaties met HTML, TypeScript en CSS.

### Basisinformatie

- **Type:** Framework
- **Taal:** TypeScript
- **Architectuur:** Component-based

---

## User Experience (UX)

### Doel

Onderzoeken hoe de gebruikerservaring is bij het gebruik van een website die met Angular is gebouwd.

### Doelgroep

**Gebruikers (Mobile First)**

- Devices: Smartphones (70%), tablets (15%), desktop (15%).
- Internet: 4G/5G, thuis-WiFi, soms trage verbinding.
- Context: Onderweg, thuis, snelle interacties.
- Randvoorwaarden: Diverse browser support, beperkte data, mobiele processors.

**Gebruikers (Desktop)**

- Devices: Desktop/laptop (85%), high-end mobile (15%).
- Internet: Snelle bedrijfsnetwerken, glasvezel thuisinternet.
- Context: Werkomgeving, thuis.
- Randvoorwaarden: Moderne browsers, JavaScript enabled, snelle processors.

**Gebruikers met beperkte connectie**

- Devices: Oudere smartphones, budget devices.
- Internet: Traag (2G/3G), data-limited.
- Context: Landelijke gebieden, beperkte connectie.
- Randvoorwaarden: Lange laadtijden.

### Rekenkracht impact

Met rekenkracht wordt bedoeld hoeveel processing power er nodig is van het apparaat om de applicatie soepel te laten draaien.

| Gebruikerscategorie | Devices | Ervaring | Benodigdheden |
| --- | --- | --- | --- |
| Gebruikers met krachtige devices | Nieuwe laptops, gamingcomputers, recente smartphones | Applicaties voelen soepel aan, geen waarneembare vertraging | Geen speciale optimalisaties nodig |
| Gebruikers met gemiddelde devices | Enkele jaren oude smartphones, standaardlaptops | Merkbare vertraging bij complexe applicaties | Basisoptimalisatie aanbevolen |
| Gebruikers met beperktere devices | Oudere smartphones, budget devices, verouderde laptops | Duidelijke prestatieproblemen, langzame laadtijden | Uitgebreide optimalisatie vereist |

### Toegankelijkheid

**WCAG**

- Screen readers: Goede ondersteuning via ARIA attributes.
- Keyboard navigation: Volledige bediening mogelijk.
- Focus management: Automatisch focusbeheer bij navigatie.

### Conclusie

Met Angular kun je snelle, responsieve applicaties bouwen dankzij de ingebouwde optimalisaties.

- Het framework maakt Progressive Web Apps mogelijk.
- Angular heeft mogelijkheden voor goede toegankelijkheid.
- Geschikt voor verschillende apparaten en gebruikers.

---

## Developer Experience (DX)

### Doel

Onderzoeken hoe prettig het is voor developers om met Angular te werken.

### Installatie

Benodigdheden:

- Node.js: Versie 20.19.0 of nieuwer.
- Teksteditor: Visual Studio Code aanbevolen.
- Terminal: Vereist voor het uitvoeren van Angular CLI-commando's.
- Development Tool: Angular Language Service voor een verbeterde development workflow.

### Angular (het framework)

Angular is het eigenlijke framework voor het bouwen van applicaties. Je kunt Angular gebruiken via npm packages.

Installatie:

```bash
npm install @angular/core @angular/common @angular/platform-browser
```

### Angular CLI (de tool)

Angular CLI is een command-line tool die het ontwikkelen gemakkelijker maakt.

Het is handig om Angular CLI globaal te installeren voor een betere development experience.

Installatie:

```bash
npm install -g @angular/cli
```

Met Angular CLI kun je:

- Nieuwe projecten genereren (`ng new`).
- Components en services aanmaken (`ng generate`).
- De development server starten (`ng serve`).
- Production builds maken (`ng build`).

### Projectstructuur

Wanneer je een Angular-project aanmaakt met `ng new <project-name>`, wordt er automatisch een standaardprojectstructuur gegenereerd.

### Conclusie

- Development gaat vlot met Angular CLI.
- De vaste projectstructuur zorgt voor overzicht.
- TypeScript zorgt voor stabiele code.
- Angular ondersteunt samenwerking binnen teams.

---

## Content Management Experience (CMX)

### Doel

Onderzoeken hoe ontwikkelaars componenten kunnen beheren, organiseren en hergebruiken in grotere Angular-projecten.

### Components

#### Standalone Components

Standalone betekent dat een Angular-component op zichzelf staat.

**Verschil:**

- Zonder standalone: Componenten moeten geregistreerd worden in een NgModule.
- Met standalone: Componenten beheren hun eigen imports en kunnen zelfstandig gebruikt worden.

Elke component moet hebben:

- Een TypeScript-class met gedrag, zoals het afhandelen van gebruikersinput en data ophalen van een server.
- Een HTML-template die bepaalt wat gerenderd wordt in de DOM.
- Een [CSS-selector](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Selectors) die definieert hoe de component in HTML gebruikt wordt.

**Versiegeschiedenis:**

| Angular-versie | Ontwikkeling |
| --- | --- |
| Angular 2-13 | Alleen NgModule-components |
| Angular 14+ | Standalone Components geïntroduceerd |
| Angular 15-20+ | Standalone wordt de aanbevolen aanpak |

### Componenten gebruiken en wijzigen

#### Nieuwe component aanmaken

```bash
ng g c components/text-block --standalone
```

#### Componenten gebruiken in andere componenten

Een component kan eenvoudig in een andere component worden geïmporteerd.

```typescript
// In je parent component
import { TextBlock } from '../components/text-block/text-block';

@Component({
  selector: 'app-parent',
  imports: [TextBlock], // Eenvoudig importeren
  template: `
    <app-text-block></app-text-block>
  `
})
```

#### Componenten aanpassen met Inputs

Met Inputs kan een component gegevens ontvangen en aangepast worden vanuit een andere component.

**Component definiëren:**

```typescript
@Component({
  selector: 'app-text-block',
  template: `<p>{{ text }}</p>`
})
export class TextBlock {
  @Input() text: string = 'Standaard tekst';
}
```

**Component gebruiken:**

```html
<app-text-block text="Mijn aangepaste tekst!"></app-text-block>
```

### Hergebruik door Custom Properties

Eén component kan op verschillende manieren worden hergebruikt door eigenschappen aan te passen.

**Voorbeeld:**

```html
<!-- Drie verschillende looks, zelfde component -->

<app-text-block
  content="Kleine tekst"
  size="small"
  color="red">
</app-text-block>

<app-text-block
  content="Grote titel"
  size="large"
  color="blue"
  [bold]="true">
</app-text-block>
```

### Conclusie

- Angular maakt het beheren van componenten eenvoudig.
- Eén component kan op meerdere plekken worden hergebruikt.
- Vanaf Angular 17+ is standalone de aanbevolen aanpak.
- Inputs maken componenten eenvoudig aanpasbaar.
- Complexe functionaliteiten zoals Three.js kunnen met Angular worden gecombineerd.

---

## Bronnen

- [Angular Installation](https://angular.dev/installation)
- [Angular Accessibility](https://angular.dev/best-practices/a11y)
- [Implementing Three.js with Angular CLI](https://dev.to/renancferro/understanding-and-implementing-threejs-with-angular-and-creating-a-3d-animation-3eea)
