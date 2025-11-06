## 🧩 Použité komponenty

### EntryModal
Modal pro vytvoření nového záznamu s formulářem.

**Props:**
- `visible: boolean` - viditelnost modalu
- `onClose: () => void` - callback pro zavření
- `onSave: (entry: EntryData) => void` - callback pro uložení

**Funkce:**
- Validace nadpisu
- Výběr data
- Víceřádkový textový vstup
- Výběr více fotografií
- Náhled fotografií s možností odstranění

### EntryList
Komponenta pro zobrazení seznamu záznamů.

**Props:**
- `entries: Entry[]` - pole záznamů
- `onEntryPress: (entry: Entry) => void` - callback pro kliknutí na záznam
- `onDeleteEntry?: (id: string) => void` - callback pro smazání

**Funkce:**
- FlatList pro optimalizovaný výkon
- Náhled prvních 3 fotografií
- Indikátor dalších fotografií
- Formátování data
- Empty state

### DetailModal
Modal pro zobrazení detailu záznamu.

**Props:**
- `visible: boolean` - viditelnost modalu
- `entry: Entry | null` - detail záznamu
- `onClose: () => void` - callback pro zavření
- `onDelete?: (id: string) => void` - callback pro smazání

**Funkce:**
- Zobrazení fotografií v plné velikosti
- Potvrzovací dialog pro smazání
- Informace o záznamu
- Formátování data

## 📝 Datové typy
```typescript
interface Entry {
  id: string;
  title: string;
  description: string;
  date: string; // ISO format
  images: string[]; // URI cesty k obrázkům
}

interface EntryData {
  title: string;
  description: string;
  date: string;
  images: string[];
}
```

## 🎨 Styling

- **Material Design** principy
- **Flexbox** pro responzivní layout
- **Shadow/Elevation** pro hloubku
- **Rounded corners** pro moderní vzhled
- **Color scheme:**
  - Primary: `#2196F3` (modrá)
  - Error: `#f44336` (červená)
  - Text: `#333` (tmavě šedá)
  - Secondary text: `#666` (středně šedá)
