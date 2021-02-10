Mivel a demo és az éles környezet ugyanazt az adatbázist használja, ezért az itteni módosítások mindkét környezetben megjelennek.

# Kiemelt események kezelése
1. Lépjünk be az adatbáziskezelő felületre itt: https://sql.aspnet.hu/mylittleadmin.aspx.
2. `User Databases` / `KFOLD_kantoratus` / `Details` / `Tables` / `Events` / `Detais` / `Open Table` (Első ikon a táblázat fölött)

A táblázatban nem Év/Sorrend sorrendben jelennek meg az események, hanem a hozzáadás sorrendjében. A weboldalon már Év/Sorrend sorrendben fognak megjelenni.

# Új esemény létrehozása
1. Kattintsunk a `New...` gombra (táblázat fölötti ikon).
2. [Szerkesszük meg az esemény részleteit](https://github.com/FanBar/Kantoratus/wiki/Kiemelt-Esem%C3%A9nyek#szerkeszt%C3%A9s).

# Esemény módosítása
1. Kattintsunk az `Edit` gombra az esemény sora mellett (ceruza ikon).
2. [Szerkesszük meg az esemény részleteit](https://github.com/FanBar/Kantoratus/wiki/Kiemelt-Esem%C3%A9nyek#szerkeszt%C3%A9s).

# Esemény törlése
1. Kattintsunk a `Delete` gombra az esemény sora mellett (piros X ikon).

# Szerkesztés
Éretelemszerűen tölsük ki az új esemény részleteit. Ha olyan Year/Order párost használunk, ami már foglalt, akkor hibaüzenetet kapunk. Ha a listához egy közbülső eseményt szeretnénk hozzáadni, először növeljük az azt követő események sorrendjét, majd csak ezután tudjuk beszúrni az új eseményt.

A `Description` mezőben lehetőségünk van formázni a szöveget a következőképpen:

## Bekezdések
Tegyük a szöveget `¶` és `§` közé.

### Példa
```
¶Lorem ipsum.§
¶Dolor sit amet.§
```

## Alcím
Tegyük a szöveget `####` és `/####` közé. Az alcímet nem szükséges bekezdésbe foglalni. Önálló sorban fog megjelenni.

### Példa
```
#### Alcím /####
¶Lorem ipsum.§
```

## Dőlt szöveg
Tegyük a szöveget `*` és `/*` közé.

### Példa
```
¶Lorem *ipsum/*.§
```

## Félkövér szöveg
Tegyük a szöveget `**` és `/**` közé.

### Példa
```
¶Lorem **ipsum/**.§
```

## Hivatkozás
Szügletes zárójelbe (`[]`) tegyük a szöveget, amit kattinhatóvá szeretnénk tenni. Magát a hivatkozást pedig szimpla zárójelbe tegyük (`()`). A szimpla zárójelben lévő rész nem lesz látható.

### Példa
```
¶Kattints [ide](http://www.kantoratus.hu/).§
```