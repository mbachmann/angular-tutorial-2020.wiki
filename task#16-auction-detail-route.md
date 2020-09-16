# Add AuctionDetail Route 

1. Create a new component `AuctionDetail` with angular-cli 
3. Get an instance of the router through DI in the class _AuctionDetailList_ with `constructor(private router: Router) { }`
2. Extend _AuctionDetailList_ with a method `onContainerClick()` which navigates to `/auctions/:id`
4. Extend the Routes 

## Result

Start the test-auction-api server in a **second console** with `$ test-auction-api` if not yet running.

Compile and start the application with

    $ ng serve

**Open project in browser**

* Open your browser with the address [http://localhost:4200/](http://localhost:4200/) 
* Click in the list on a _auction-list-detail_ item. It shall navigate to a _AuctionDetail _(_/auctions/id_)

## Hints

`$ ng generate component auction-detail`

### File auction-list-detail.component.ts

Declare a constructor and a onContainerClick methdod on the _AuctionListDetailComponent_ class.

```TypeScript
constructor(private router: Router) { }

onContainerClick() {
    this.router.navigate(['/auctions/' + this.auction.id]);
}
```


### File auction-list-detail.component.html

Extend the container with a click event.

```HTML
<div class="container top" (click)="onContainerClick()" >
```

### File auction-list-detail.component.scss

Extend the Stylesheet for a hover effect.

```css
.container:hover {
  background:#F3F3F3;
  -webkit-border-radius: 5px 5px 5px 5px;
  border-radius: 5px 5px 5px 5px;
  cursor: pointer;
}

```

### app-routing.module.ts

Extend the routes Definition. 

```typescript
{ path: 'auctions/:id', component: AuctionDetailComponent }
```

