# Step by step Tutorial for an Auction App with Angular 10

Welcome to the ase2-angular-education wiki!

This wiki contains the tasks and hints of the Angular introduction lectures. The tasks allow exercising the theorie described in the slide desk. The result of each step can be analyzed in the source code by using the branches `git checkout -b <branch>`. Each result of an individual task is available in this code repository.

* **Task#00:** Install the tooling like and create the project structure. Adjust some files for achieving a browser compatibility.

* **Task#01:** Create a _AuctionList_ component with ng(-cli) and use the new component in the _AppComponent_ view

* **Task#02:** Create a _MouseEventDisplay_ component with ng(-cli) and display the mouse coordinates

* **Task#03:** Add a `headerTitle: string` input to your _AuctionList_ Component.

* **Task#04:** Add a `titleClicked` event to the AuctionListComponent. An _EventBinding_ for Title `<h3>` shall be added.  The `titleClicked` Event shall be written to the _console_.

* **Task#05:** An auctions variable shall be initialized by an array of five auction-items. The array shall be written to the browser by using the structure syntax *ngFor.

* **Task#06:** Create an interface for a single auction in the shared folder. The auction interface consists of the depending interfaces based on the domain model from the requirement analysis. Create the file _auction-data.ts_ in the shared folder, which contains at least 3 objects of _auctions_. Initialize the _auctions_ field in the _AuctionListComponent_ with the _AUCTION_DATA_ constant.

* **Task#07:** Create a _AuctionDataService_ in the shared folder. Create a method `getAuctions()` that returns an array of Auctions Load the data from the _AuctionDataService_ through the DI into the class `AuctionListComponent`.

* **Task#08:** Define sccs as the Default style to your project. Install and configure Bootstrap Version 4.0. Install and configure Font Awesome.

* **Task#09:** . Create a AuctionListDetails component with ng(-cli) . Use the new component in the AuctionListComponent view.

* **Task#10:** Create the `getObservableAuctions()` method in the _AuctionDataService_ class. Subscribe to it in the _AuctionList_ component by adapting the `constructor()` method.

* **Task#11:** Refactor components: they should load data in ngOnInit()-method. Unsubscribe in the ngOnDestroy()-method.

* **Task#12** Inject Http in _AuctionDataService_ and load data from local API in _AuctionData_ service via `http.get(URL)`. The data is served from a _test-auction-api_ which can be installed by npm.

* **Task#13** Add the file app.routing.ts in folder ./src/app

* **Task#14** Add a route _/auctions_ for the _AuctionListComponent_.

* **Task#15** Add the routerOutlet to the template of the AppComponent and define a Default route to /auctions

* **Task#16** Create a new component _AuctionDetail_ with _angular-cli_ and display all necessary data of a specific _auction_ in the view. Extend _AuctionList_ with _routerLink (and id)_ and extend the routes.

* **Task#17** Read the _ActiveRoute_ params and display it in the console log.

* **Task#18** Load one auction item from the backend and display some fields. Expand the _AuctionDataService_ with the CRUD methods.

* **Task#19** Add view functionality to the auction detail view. Create a _HelperService_ class for the date and time computations.

* **Task#20** Add a layout with a menu and a home page.

* **Task#21** Refactor the project with an _auction module_ and a _module specific router_.

* **Task#22** Introduce an intelligent mock server.

* **Task#23** Introduce a jwt signing, decoding and verifying service for the mock server.

* **Task#24** Create a user service.

* **Task#25** Create an _authentication service_. The goal of this task is to create an _authentication service_, which handles the _login_ and _logout_ procedure.

* **Task#26** Create an alert service

* **Task#27** Build a simple login dialog

* **Task#28** Build a registration dialog

* **Task#29** build a JWT interceptor

* **Task#30** Access a protected resource

* **Task#31** Build a simple can activate guard
