# Add an Auction Interface

1. Create an interface for a single` auction `in the shared Folder.
   The `auction` interface consists of the depending interfaces based on the domain model
2. Create a data file _auction-data.ts_ in the shared Folder, which contains at least 3 objects of `auctions`.
   The constant `AUCTION-DATA: Auction[]` is exported
3. Initialize the auctions field in the `AuctionListComponent` with the `AUCTION_DATA` constant
4. Change the title in the _auction-list.component.html_ file to `auction.auctionItem.title`

## Result

Compile and start the application with

    ng serve

Open your browser
* Open your browser with the address [http://localhost:4200/](http://localhost:4200/)
* you should see all three auction titles


## Domain Model
The Domain model from the analysis defines the structure of the model:

![domain-model.png](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/domain-model.png)


## Folder structure

Source files containing elements, which are use by several other components or classes shall be moved to folders with name **shared**.

```
src
\- main.ts
\- app
   \- auction-list
      \- auction-list.component.css
      \- auction-list.component.html
      \- auction-list.component.ts
      \- auction-list.component spec.ts
   \- shared
      \- auction.ts
      \- auction-data.ts
   \- app.module.ts
   \- app.component.ts
   \- index.html
```

## Hints

Generate the Interface Auction in the shared folder

    ng g interface shared/auction

### File auction.ts

The auction Interface shall contain the entities:

- Auction
- Auction Item (embeddable)
- Category
- seller (user Name from user account)
- buyer (user Name from user account)
- PendingPayments
- PaymentInstrument

```typescript
export interface Auction {
  id: number;
  seller: string;
  category: Category;
  auctionItem: AuctionItem;
  bids: Bid[];
  startDateTime: Date;
  startingPrice: number;
  endDateTime: Date;
  isFixedPrice: boolean;
  minBidIncrement: number;
  fixedPrice: number;
  pendingPayment?: PendingPayment;
}

```
```TypeScript
export interface Category {
  id: number;
  name: string;
  description: string;
}
```
```TypeScript
export interface Bid {
  id: number;
  amount: number;
  cancelExplanation: string;
  placedAtDateTime: Date;
  buyer: string;
}
```
```TypeScript
export interface AuctionItem {
  description: string;
  picture: string;
  title: string;
}
```
```TypeScript
export interface PendingPayment {
  id: number;
  amount: number;
  date: Date;
}
```
```TypeScript
export interface PaymenTransaction {
  id: number;
  date: Date;
  paymentInstrument: PaymentInstrument;
}
```
```TypeScript
export interface PaymentInstrument {
  id: number;
  date: Date;
  transactionInfo: any;
}
```



### File auction-data.ts

This file contains the constant `AUCTION-DATA: Auction`. The constant is initialized with 3 objects of Auction. Each Auction contains 3 bids with a buyer, a category and an AuctionItem. The file was created without ng generate.

```typescript
import {Auction} from './auction';

export const AUCTION_DATA: Auction[] =
  [
    {
      id: 1,
      seller: 'Felix',
      category: {id: 1, name: 'Bikes', description: 'Motor bikes'},
      auctionItem:
        {
          title: 'Yamaha YZF R1 Sports Bike',
          description: 'Ready to take a "walk" on the wild side ',
          picture: '01-yamaha-blue.png'
        },
      startDateTime: getDate(-5),
      startingPrice: 4000,
      fixedPrice: 5000,
      bids:
        [
          {id: 1, amount: 4100, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Max'},
          {id: 2, amount: 4200, cancelExplanation: '', placedAtDateTime: getDate(-3), buyer: 'Klaus'},
          {id: 3, amount: 4300, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Nadja'}
        ],
      endDateTime: getDate(1),
      isFixedPrice: false,
      minBidIncrement: 100
    },
    {
      id: 2,
      seller: 'Max',
      category: {id: 1, name: 'Bikes', description: 'Motor bikes'},
      auctionItem:
        {
          title: 'Yamaha FZ V2.0 FI ',
          description: 'Nice for a city ride',
          picture: '02-yamaha-aquamarine.png'
        },
      startDateTime: getDate(-5),
      startingPrice: 2200,
      fixedPrice: 3000,
      bids:
        [
          {id: 4, amount: 2200, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Felix'},
          {id: 5, amount: 2300, cancelExplanation: '', placedAtDateTime: getDate(-3), buyer: 'Nadja'},
          {id: 6, amount: 2400, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Klaus'}
        ],
      endDateTime: getDate(1),
      isFixedPrice: false,
      minBidIncrement: 100
    },
    {
      id: 3,
      seller: 'Klaus',
      category: {id: 1, name: 'Bikes', description: 'Motor bikes'},
      auctionItem:
        {
          title: 'Yamaha SZ RR V 2.0',
          description: 'The stylish bike with a nice red color',
          picture: '03-yamaha-red.png'
        },
      startDateTime: getDate(-5),
      startingPrice: 1000,
      fixedPrice: 2000,
      bids:
        [
          {id: 7, amount: 1000, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Max'},
          {id: 8, amount: 1100, cancelExplanation: '', placedAtDateTime: getDate(-3), buyer: 'Nadja'},
          {id: 9, amount: 1200, cancelExplanation: '', placedAtDateTime: getDate(-4), buyer: 'Felix'}
        ],
      endDateTime: getDate(1),
      isFixedPrice: false,
      minBidIncrement: 100
    }
  ];

function getDate(days: number): Date {
  return addDays(new Date(), days);
}

function addDays(date: Date, days: number): Date {
  date.setDate(date.getDate() + days);
  return date;
}

```

### File auction-list.component.ts

The field auctions is initialized with `AUCTION_DATA`. Delete the existing array auctions.

```typescript
export class AuctionListComponent implements OnInit {
  @Input() headerTitle: string;
  @Output() titleClicked = new EventEmitter<string>();

  auctions: Auction[] = AUCTION_DATA;
...
...
```

### File auction-list.component.html

Change the title in the for-loop of the auction-list.component.html file to auction.auctionItem.title

```html
<div
        *ngFor="let auction of auctions; let isOdd=odd; ">
  <div c>
    <p [class.highlight]="isOdd">{{auction.auctionItem.title}}</p>
  </div>
</div>
```
