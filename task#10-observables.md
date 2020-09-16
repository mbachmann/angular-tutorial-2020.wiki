# Create an Observable

1. Create the `getObservableAuctions()` method in the _AuctionDataService_ class. We are using the rxjs library version 6. The method should use `of()`.
    The version 5 library was using `Observable.of()`. The imports have changed from version rxjs 5 to 6.
2. Subscribe to it in the _AuctionList_ component by adapting the `constructor()` method.

## Result

Compile and start the application with

    ng serve

Open project in browser
* Open your browser with the address [http://localhost:4200/](http://localhost:4200/)
* In the browser window shall appear:

<br/>

![task9-result.png](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/task9-result.png)

<br/>

## Hints

### AuctionDataService in file src/app/shared/auction-data.service.ts

Create a new method `getObservableAuctions()`. Please be awere the _import_ for `Observable.of` is `import {Observable} from 'rxjs/Rx';`

```typescript
import { Injectable } from '@angular/core';
import {Auction} from './auction';
import {AUCTION_DATA} from './auction-data';
import {Observable, of} from 'rxjs';

@Injectable()
export class AuctionDataService {

  private auctions: Auction[] = AUCTION_DATA;

  constructor() { }

  public getAuctions() {
    return this.auctions;
  }

  getObservableAuctions(): Observable<Auction[]> {
    return of(this.auctions);
  }
}

```

### AuctionListComponent file `src/app/auction-list/auction-list.component.ts`

Implement the AuctionListComponent. Add auctionsObservable and auctionsSubscrition.

```TypeScript
import {Component, EventEmitter, Input, OnDestroy, OnInit, Output} from '@angular/core';
import {Auction} from '../shared/auction';
import {AuctionDataService} from '../shared/auction-data.service';
import {Observable} from 'rxjs';
import {Subscription} from 'rxjs';

@Component({
  selector: 'app-auction-list',
  templateUrl: './auction-list.component.html',
  styleUrls: ['./auction-list.component.scss']
})
export class AuctionListComponent implements OnInit {
  @Input() headerTitle: string;
  @Output() titleClicked = new EventEmitter<string>();

  auctions: Auction[];
  auctionsObservable: Observable<Auction[]>;
  auctionSubscription: Subscription;

  constructor(private auctionDataService: AuctionDataService) {
    // this.auctions = auctionDataService.getAuctions();
    this.auctionsObservable = auctionDataService.getObservableAuctions();
    this.auctionSubscription = this.auctionsObservable.subscribe(data => this.auctions = data);
  }

  ngOnInit() {
  }

  onTitleClicked(event: MouseEvent): void {
    this.titleClicked.emit('Title clicked' + event.type);
  }

}

```




