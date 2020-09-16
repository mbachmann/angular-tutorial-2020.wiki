# Build an AuctionListDetail component

1. Create a AuctionListDetails component with ng(-cli).
   The new component shall produce a list with auction data including an image.
   You can see a printscreen under *result* how this component shall look like.

2. Use the new component in the AuctionListComponent view

3. Create a folder src/assets and download some images from the github.

## Result

Compile and start the application with

    ng serve

Open project in browser
* Open your browser with the address [http://localhost:4200/](http://localhost:4200/)
* In the browser window shall appear:

<br/>

![task9-result.png](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/task9-result.png)

<br/>

## src Folder structure

Source files containing elements, which are use by several other components or classes shall be moved to folders with name **shared**.

```
src

\- app
   \- auction-list
      \- auction-list.component.css
      \- auction-list.component.html
      \- auction-list.component.ts
      \- auction-list. component spec.ts
    \- auction-list-detail
       \- auction-list-detail.component.css
       \- auction-list-detail.component.html
       \- auction-list-detail.component.ts
       \- auction-list-detail. component spec.ts
    \- mouse-event-display
       \- mouse-event-display.component.css
       \- mouse-event-display.component.html
       \- mouse-event-display.component.ts
       \- mouse-event-display. component spec.ts
   \- shared
      \- auction.ts
      \- auction-data.service.spec.ts
      \- auction-data.service.ts
      \- auction-data.ts
   \- app.module.ts
   \- app.component.html
   \- app.component.spec.ts
   \- app.component.ts
   \- app.component.scss
\- assets
    \- 01-yamaha-blue.png
    \- 02-yamaha-aquamarine.png
    \- 03-yamaha-red.png
\- environments
   \- environment.prod.ts
   \- environment.ts
\- _variables.scss
\- app.constants.ts
\- favicon.ico
\- index.html
\- main.ts
\- polyfills.ts
\- styles.scss
\- test.ts
\- tsconfig.app.jsop
\- tsconfig.spec.json
\- typings.d.ts
```


## Hints

* `ng generate component auction-list-detail`

### app.constants.ts

Create the file _app.constants.ts_ directly under _./src/app_. It contains some generic constants.

```TypeScript
export const CURRENCY_STRING = 'CHF';
```


### Implement the _auction-list-detail.component.ts_

The auction variable is passed by @Input decorator. The method `getLocalDate(date: Date): string `is formatting the
date to localized numeric values. The `getAmount()` method is checking if there are already bids available.

```TypeScript
import {Component, Input, OnInit} from '@angular/core';
import {Auction} from '../shared/auction';
import {CURRENCY_STRING} from '../app.constants';

@Component({
  selector: 'app-auction-list-detail',
  templateUrl: './auction-list-detail.component.html',
  styleUrls: ['./auction-list-detail.component.scss']
})
export class AuctionListDetailComponent implements OnInit {
  @Input() auction: Auction;
  constructor() { }

  ngOnInit() {
  }

  getLocalDate(date: Date): string {
     // let options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
     return (date.toLocaleString(undefined, { hour12: false }));
  }

  getAmount(): number {
    let amount: number = this.auction.startingPrice;
    if (this.auction.bids.length > 0) {
      amount = this.auction.bids[this.auction.bids.length - 1].amount;
    }
    return amount;
  }

  getCurrencyString (): string {
    return CURRENCY_STRING;
  }
}

```


### The HTML layout in the file _auction-list-detail.component.html_

The layout is based on the bootstrap container class. There columns are structuring the layout for Image, title and text and price and date information. The Price Information is only display if either a fixedPrice or startingPrice is set.

```html
<div class="container top">

  <div class="row ">
    <div class="col" align="center">
      <img class="auction-image" src="assets/{{auction.auctionItem.picture}}"/>
    </div>
    <div class="col">
      <p class="title"><b>{{auction.auctionItem.title}}</b></p>
      <p class="text">{{auction.auctionItem.description}}</p>
    </div>
    <div class="col" align="right">
      <span *ngIf="auction.startingPrice > 0">
        <p class="text">{{auction.bids.length + " "}} bids<br/>
          <b class="text-auction-price">{{getCurrencyString() + " " + getAmount().toFixed(2)}}</b>
        </p>
      </span>
      <span *ngIf="auction.fixedPrice > 0">
        <p class="text" >
          buy now  <br/>
          <b class="text-fixed-price">{{getCurrencyString() + " " + auction.fixedPrice.toFixed(2)}}</b>
        </p>
      </span>

    </div>

  </div>
  <div class="row ">
    <div class="col">
      <p class="text-date"> <i class="fa fa-calendar"></i> {{" " + getLocalDate(auction.endDateTime)}}</p>

    </div>

  </div>
</div>

```

### Styling _auction-list-detail.component.scss_

The styling is done for desktop and mobile screen formats.

```css
.container{
  padding-top: 15px;
  padding-bottom: 15px;
  margin-top: auto;
  margin-bottom: auto;
  @media screen and (max-width: 699px) {
    padding: 5px;
    margin-left: 5px;
    margin-right: 5px;
  }
}

.title{
  @media screen and (max-width: 699px) {
    font-size: 11px;
  }
}

.text{
  @media screen and (max-width: 699px) {
    font-size: 9px;
    margin-bottom: 5px;
  }
}
.text-fixed-price{
  color: yellowgreen;
  @media screen and (max-width: 699px) {
    font-size: 9px;
    margin-bottom: 5px;
  }
}
.text-auction-price{
  color: orangered;
  @media screen and (max-width: 699px) {
    font-size: 9px;
    margin-bottom: 5px;  }
}

.text-date{
  text-align: right;
  margin-bottom: 5px;

  @media screen and (max-width: 699px) {
    font-size: 9px;
  }
}

.bottom {
  border-bottom: 1px solid #ccc;
}

.top {
  border-top: 1px solid #ccc;
}

.col:not(:last-child) {
  border-right: 1px solid #ccc;
  padding-left: 5px;
  padding-right: 5px;
}

.row {
  @media screen and (max-width: 699px) {
    padding-bottom: 0;
    padding-top: 0;
  }
}

.auction-image{
  width:150px;
  margin-right:5px;
  margin-left:5px;
  @media screen and (max-width: 699px) {
    width:80px;
  }
}

```

### Integrate the new component in _auction-list.component.html_

Remove the `<app-mouse-event-display></app-mouse-event-display>` and the div with `*ngFor`.

```html

<h3 (click)="onTitleClicked($event)">{{headerTitle}}</h3>

<div *ngFor="let auction of auctions; let isOdd=odd; ">
  <div>
        <app-auction-list-detail [class.highlight]="isOdd" [auction]=auction></app-auction-list-detail>
  </div>
</div>
```

### Create the folder src/assets and download 3 images

The three images contain illustration of some bikes. The images are in the github repository.

https://github.com/mbachmann/angular-tutorial-2020/blob/task%2309-auction-list-detail/src/assets/01-yamaha-blue.png
https://github.com/mbachmann/angular-tutorial-2020/blob/task%2309-auction-list-detail/src/assets/02-yamaha-aquamarine.png
https://github.com/mbachmann/angular-tutorial-2020/blob/task%2309-auction-list-detail/src/assets/03-yamaha-red.png
