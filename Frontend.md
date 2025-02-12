# 📖 MnemosineFE - Frontend Documentation

## 📌 Prerequisiti

Prima di iniziare, assicurati di avere installati:

- **Node.js** (versione consigliata: **LTS**, verifica con `node -v`)
- **Angular CLI** (installa con `npm install -g @angular/cli`)
- **Git** (per la gestione del codice sorgente)

> **Nota**: I codici scritti in questo documento sono solo esempi e non rappresentano alcun codice reale di questo repository o un approccio completo per lo sviluppo di un progetto Angular.

## 🚀 Installazione

1️⃣ **Clona il repository:**

```sh
git clone https://github.com/is-sobrero/mnemosineFE.git
cd MnemosineFE
```

2️⃣ **Installa le dipendenze:**

```sh
npm install
```

3️⃣ **Avvia il server di sviluppo:**

```sh
ng serve
```

Ora puoi accedere all'applicazione su `http://localhost:4200/` 🚀

## ✏️ Creare Nuovi Componenti

Per generare un nuovo componente, puoi usare il comando:

```bash
ng generate component nome-componente
```

Puoi anche generare altri tipi di entità come direttive, pipe, servizi, classi, guardie, interfacce, enum e moduli, ad esempio:

```bash
ng generate directive nome-direttiva
ng generate pipe nome-pipe
```

### Costruire il Progetto

Per creare una versione ottimizzata del progetto per la produzione, esegui:

```bash
ng build
```

I file compilati saranno salvati nella cartella `dist/`.

### Eseguire i Test Unitari

Per eseguire i test unitari, utilizza il comando:

```bash
ng test
```

Questo avvierà Karma, uno strumento di test per il codice Angular, per eseguire i test definiti nel progetto.

## Eseguire i Test End-to-End

Per eseguire i test end-to-end (E2E), che simulano l'interazione dell'utente con l'app, usa il comando:

```bash
ng e2e
```

Prima di eseguire i test E2E, è necessario configurare un pacchetto di test specifico per questo scopo.

## 🏗️ Struttura del Progetto

Il codice è organizzato in modo modulare per migliorare la leggibilità e la gestione delle dipendenze.

📂 **src/**  
├── 📂 **app/** _(contiene il codice principale dell'applicazione)_  
│ ├── 📂 **components/** _(componenti UI, Smart/Dumb Components)_  
│ ├── 📂 **services/** _(servizi per la logica di business e chiamate HTTP)_  
│ ├── 📂 **modules/** _(moduli funzionali con lazy loading)_  
│ ├── 📂 **guards/** _(Auth Guards per la protezione delle pagine)_  
│ ├── 📂 **routing/** _(gestione delle rotte con Angular Router)_  
│ ├── 📄 **app.module.ts** _(modulo principale dell'applicazione)_  
│ ├── 📄 **app.component.ts** _(componente root dell'app)_  
├── 📂 **assets/** _(immagini, icone, file statici)_  
├── 📄 **angular.json** _(configurazione di Angular CLI)_  
├── 📄 **package.json** _(gestione delle dipendenze del progetto)_

### 📌 **1. Componenti (Components)**

I componenti sono suddivisi secondo il paradigma **Smart/Dumb Components**:

- **Smart Components (Container Components)**: gestiscono la logica e lo stato dell'applicazione, delegando la UI ai Dumb Components.
- **Dumb Components (Presentational Components)**: sono riutilizzabili, ricevono dati tramite `@Input()` e inviano eventi tramite `@Output()`.

Esempio di un **Dumb Component** (`button.component.ts`):

```ts
import { Component, Input, Output, EventEmitter } from "@angular/core";

@Component({
  // decoratore
  selector: "app-button", // selezionatore di Angular
  template: `<button (click)="onClick()">{{ label }}</button>`, // template HTML
  styleUrls: ["./button.component.scss"], // file CSS
})
export class ButtonComponent {
  // classe del componente bottone
  @Input() label!: string; // input del componente (label del bottone)
  @Output() clicked = new EventEmitter<void>(); // output del componente quando cliccato

  onClick() {
    // funzione che richiamata quando il bottone viene cliccato
    this.clicked.emit(); // emittiamo l'evento cliccato
  }
}
```

### 📌 **2. Servizi (Services)**

I servizi gestiscono:  
✅ Le chiamate HTTP al backend con **HttpClient**  
✅ La gestione dello stato con **RxJS**

Esempio di **Service** (`auth.service.ts`):

```ts
import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";

@Injectable({
  providedIn: "root", // servizio globale
})
export class AuthService {
  // servizio di autenticazione
  private apiUrl = "https://api.mnemosine.com/auth"; // url dell'API di autenticazione

  constructor(private http: HttpClient) {} // costruttore per iniettare HttpClient

  // metodo per effettuare il login, ritorna un Observable
  login(credentials: { email: string; password: string }): Observable<any> {
    return this.http.post(`${this.apiUrl}/login`, credentials);
  }
}
```

### 📌 **3. Moduli (Modules)**

L'app è suddivisa in **moduli funzionali**, con **lazy loading** per migliorare le performance.  
Esempio di **modulo feature** (`dashboard.module.ts`):

```ts
import { NgModule } from "@angular/core";
import { CommonModule } from "@angular/common";
import { DashboardComponent } from "./dashboard.component";
import { DashboardRoutingModule } from "./dashboard-routing.module";

@NgModule({
  declarations: [DashboardComponent],
  imports: [CommonModule, DashboardRoutingModule],
})
export class DashboardModule {}
```

### 📌 **4. Routing**

La navigazione è gestita con **Angular Router**.  
Le sezioni protette usano **Auth Guards** per impedire l’accesso agli utenti non autenticati.

Esempio di **Auth Guard** (`auth.guard.ts`):

```ts
import { Injectable } from "@angular/core";
import { CanActivate, Router } from "@angular/router";
import { AuthService } from "../services/auth.service";

@Injectable({
  providedIn: "root",
})
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(["/login"]);
    return false;
  }
}
```

Esempio di **definizione delle rotte** (`app-routing.module.ts`):

```ts
import { NgModule } from "@angular/core";
import { RouterModule, Routes } from "@angular/router";
import { AuthGuard } from "./guards/auth.guard";

const routes: Routes = [
  { path: "", redirectTo: "dashboard", pathMatch: "full" },
  {
    path: "dashboard",
    loadChildren: () =>
      import("./modules/dashboard/dashboard.module").then(
        (m) => m.DashboardModule
      ),
    canActivate: [AuthGuard],
  },
  {
    path: "login",
    loadChildren: () =>
      import("./modules/auth/auth.module").then((m) => m.AuthModule),
  },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

---

## 🛠️ Convenzioni di Sviluppo

🔹 **Nomi chiari e descrittivi** per componenti, servizi e variabili.  
🔹 **Uso di interfacce TypeScript** per tipizzare i dati (`User`, `Post`, ecc.).  
🔹 **RxJS** per la gestione degli stream di dati asincroni.  
🔹 **Material Design** per una UI moderna e accessibile.

---

## 🏗️ Build e Deploy

Per generare una build ottimizzata per la produzione:

```sh
ng build --configuration=production
```

Il codice compilato si troverà in `dist/`.

---

## 🔗 Risorse Utili

📖 **Documentazione Angular**: [angular.io/docs](https://angular.io/docs)  
🎨 **Material Design**: [material.angular.io](https://material.angular.io)  
⚡ **RxJS**: [rxjs.dev](https://rxjs.dev)

Se hai dubbi, chiedi pure al team o apri una issue su GitHub! 🚀🔥
