# Format the Auction Detail View

* Format the view an display dates in local date format
* enable or disable parts of the view depending on the auction state

## Result

Start the test-auction-api server in a **second console** with `$ test-auction-api` if not yet running.

Compile and start the application with

    $ ng serve

Open project in browser
* Open your browser with the address [http://localhost:4200/](http://localhost:4200/)
* Click in the list on a _auction-list-detail_ item. It shall navigate to a _AuctionDetail _(_/auctions/id_)
* You should see a page like the following illustration.


![auction-detail-view-02.png](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/auction-detail-view-02.png)

In order to change the data of the test-auction-api, you can change the data by finding the installation
folder of the global installed nodejs programs.

On Mac it could be on:
```
/Users/<username>/.nvm/versions/node/<node-version>/lib/node_modules/test-auction-api/
```
You can open the file _db.json_ and change the dates to your needs. Please make sure the starting time is in the past and the end time in the future. The After changing the file, the program test-auction-api has to be restarted.


## Hints


Generate with ng-cli:

`$ ng generate service shared/helper`

Source files containing elements, which are use by several other components
or classes shall be moved to folders with name **shared**.

### File shared/helper.service.ts

Create a method  `timeConversion(millisec): string` and a method `computeTimeLeft(endDateTime: Date): string` in class _HelperService_.

The following code contains the implementation of the two methods.

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class HelperService {

  constructor() { }

  timeConversion(millisec): string {

    const seconds: number = (millisec / 1000);
    const minutes: number = (millisec / (1000 * 60));
    const hours: number = (millisec / (1000 * 60 * 60));
    const days: number = (millisec / (1000 * 60 * 60 * 24));

    if (seconds < 60) {
      return seconds.toFixed(1) + ' Sec';
    } else if (minutes < 60) {
      return minutes.toFixed(1) + ' Min';
    } else if (hours < 24) {
      return hours.toFixed(1) + ' Hrs';
    } else {
      return days.toFixed(1) + ' Days';
    }
  }

  computeTimeLeft(endDateTime: Date): string {
    const currentTime = new Date();
    if (endDateTime.valueOf() - currentTime.valueOf() > 0) {
      return this.timeConversion(endDateTime.valueOf() - currentTime.valueOf());
    } else {
      return '0';
    }
  }

}

```

### File app.module.ts

Add the HelperServide to the list of providers.

```typescript
    providers: [
        {
            provide: HTTP_INTERCEPTORS,
            useClass: AngularDateHttpInterceptor,
            multi: true
        } ,AuctionDataService, HelperService
    ],

```

### File auction-detail.component.ts

We expand the _class AuctionDetailComponent_ with the view functionality.

```typescript
import {Component, OnDestroy, OnInit} from '@angular/core';
import {ActivatedRoute, Router} from '@angular/router';
import {AuctionDataService} from '../shared/auction-data.service';
import {Subscription} from 'rxjs';
import {Auction} from "../shared/auction";
import {CURRENCY_STRING} from "../app.constants";
import {HelperService} from "../shared/helper.service";

@Component({
  selector: 'app-auction-detail',
  templateUrl: './auction-detail.component.html',
  styleUrls: ['./auction-detail.component.scss']
})
export class AuctionDetailComponent implements OnInit, OnDestroy {

  auction: Auction;
  private routeSubscription: Subscription;
  private subscription: Subscription;
  private isFocusBid = false;

  constructor(private auctionDataService: AuctionDataService,
              private route: ActivatedRoute,
              private router: Router,
              private helperService: HelperService) {

  }

  ngOnInit() {
    this.routeSubscription = this.route.params.subscribe(params => {
      console.log(params['id']);
      this.subscription = this.auctionDataService.getHttpAuction(params['id']).subscribe(
        auction => {
          this.auction = auction;
          // console.log('auction: ' + auction);
          // this.adjustDate();
        },
        err => console.log(err)
      );

    });
  }

  ngOnDestroy() {

    if (this.routeSubscription != null) {
      this.routeSubscription.unsubscribe();
    }

    if (this.subscription != null)  {
      this.subscription.unsubscribe();
    }
  }

  getLocalDate(date: Date): string {
    // let options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
    return (date.toLocaleString(undefined, {hour12: false}));
  }

  tick(interval) {
    this.computeTimeLeft();
  }

  adjustDate() {
    const currentTime = new Date();
    this.auction.endDateTime = new Date(currentTime.valueOf() + 100000);
    this.auction.startDateTime = new Date();
  }

  getAmount(): number {
    let amount: number = this.auction.startingPrice;
    if (this.auction.bids.length > 0) {
      amount = this.auction.bids[this.auction.bids.length - 1].amount;
    }
    return amount;
  }

  getBidAmount(): number {
    let amount: number = this.auction.startingPrice;
    if (this.auction.bids.length > 0) {
      amount = this.auction.bids[this.auction.bids.length - 1].amount;
      amount = amount + this.auction.minBidIncrement;
    }
    return amount;
  }

  computeTimeLeft(): string {

    if (this.auction == null) {
      return;
    }

    let timeLeft: string = this.helperService.computeTimeLeft(this.auction.endDateTime);
    if (timeLeft == '0') {
      return 'Auction has ended';
    }
    return timeLeft;
  }

  isAuctionActive(): boolean {
    return this.hasAuctionStarted() && !this.hasAuctionEnded();
  }

  hasAuctionStarted(): boolean {
    return (new Date().valueOf() > this.auction.startDateTime.valueOf());
  }

  hasAuctionEnded(): boolean {
    return (new Date().valueOf() > this.auction.endDateTime.valueOf());
  }


  getCurrencyString(): string {
    return CURRENCY_STRING;
  }

  onContainerClick() {
    this.router.navigate(['/auctions/' + this.auction.id]);
  }

  onFocusInBid() {
    this.isFocusBid = true;
  }

  onFocusOutBid() {
    this.isFocusBid = false;
  }
}

```

### File auction-detail.component.html

We display for the moment some of the data like:

* auction.auctionItem.title
* auction.auctionItem.description
* auction.auctionItem.picture,
* auction.endDateTime

```HTML
<div *ngIf="auction" class="container top bottom" (click)="onContainerClick()" >

  <div class="row ">
    <!-- Image  ---------------------------------------------------------------- -->
    <div class="col-sm-7" align="center">
      <img class="auction-image" src="assets/{{auction.auctionItem.picture}}"/>
    </div>

    <!-- Right column  ---------------------------------------------------------- -->
    <div class="col-sm-5">
      <!-- Title  --------------------------------------------------------------- -->

      <div class="row">
        <div class="col col-nolr-padding">
          <p class=" top-line title"><b>{{auction.auctionItem.title}}</b></p>
          <p class="text">{{auction.auctionItem.description}}</p><br/>
        </div>
      </div>

      <!-- End Date ------------------------------------------------------------- -->
      <div class="row top">
        <div class="col col-nolr-padding">
          <p class="text">Time left: {{" " + computeTimeLeft()}}</p>
        </div>
        <div class="col">
          <p class="text-date"> <i class="fa fa-calendar"></i> {{" " + getLocalDate(auction.endDateTime)}}</p>
        </div>
      </div>

      <!-- Bid ----------------------------------------------------------------- -->
      <div class="row row-bg-color top"  *ngIf="auction.startingPrice > 0 && isAuctionActive()">

        <div class="col ">
          <p class="text">latest bid</p>
          <p class="text-auction-price">
            <b class="text-auction-price">{{getCurrencyString() + " " + getAmount().toFixed(2) }}</b>
          </p>
        </div>

        <div class="col ">
          <p class="text">Your bid </p>
          <input (focusin)="onFocusInBid()" (focusout)="onFocusOutBid()" class="form-control  text-right" type="number" min={{getBidAmount()}} value={{getBidAmount()}} id="yourbid" >
          <p *ngIf="isFocusBid" style="padding-top:5px">Enter {{getCurrencyString() + " " + getBidAmount().toFixed(2)}} or more.
            The smallest increment is {{getCurrencyString() + " " + auction.minBidIncrement.toFixed(2)}}</p>
        </div>

      </div>

      <div class="row row-bg-color" *ngIf="auction.startingPrice > 0  && isAuctionActive()">

        <div class="col" style="padding-top:10px">
          <button class="btn btn-primary btn-block" style="background-color:orangered; border:0px solid orangered;">Place bid</button>
        </div>

      </div>

      <!-- Buy now ------------------------------------------------------------------- -->
      <div class="row row-bg-color" *ngIf="auction.fixedPrice > 0  && isAuctionActive()">

        <div class="col" style="padding-top:10px">
          <p class="text">buy now</p>
          <p class="text">
            <b class="text-fixed-price">{{getCurrencyString() + " " + auction.fixedPrice.toFixed(2)}}</b>
          </p>
        </div>

      </div>

      <div class="row row-bg-color bottom" *ngIf="auction.fixedPrice > 0 && isAuctionActive()">

        <div class="col">
          <button class="btn btn-primary btn-block"  style="background-color:yellowgreen; border:0px solid yellowgreen;"
          >Buy now</button>
        </div>

      </div>
    </div>
  </div>

</div>


```


### File src/styles.scss

Add the following styles to the file _auction-detail.component.scss_.

```css
@import 'variables';
@import '~bootstrap/scss/bootstrap';
@import '~font-awesome/css/font-awesome.css';
$font-stack:    Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 80% $font-stack;
  color: $primary-color;
}

h4, .h4 {
  font-size: 0.8 * $h4-font-size;
  color: $primary-color;
}


```
