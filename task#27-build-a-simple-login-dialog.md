# Build a simple Login Dialog

The goal of this task is to create a simple login dialog, which handles delivery the login, password and rememberMe
information to the backend. The login event, which is alread subscribable by the authenticationService.currentUser,
shall be used to change the navbar. After login, the two links register and login can be replaced by a logout link.
The home component shall hide the big sign-up button after login.


1. Create the `Login` component
2. Link the component with the authentication service
3. Refactor the `User` class and move some of the functionality like `isLoggedIn()`, `extractTokenInfo()`, `isTokenExpired()` into it
4. Refactor the `Navbar` component for reacting to the login and logout events
5. Refactor the `Home` component for reacting on the login and logout events.
6. Refactor the `app.module` and the `app-routing.module` and add the `ReactiveFormsModule` and the `LoginComponent`
7. Creating a `util` file to put some of the often used functionality like `nowEpochSeconds()`, `createExpiresDateTime()` and `init()` into it
8. Refactor the `app/shared/helper/index.ts` file to avoid circular dependencies.
9. Refactor the `create-user.service` because of the new methods in the `User` model
10. Refactor the `authentication.service` because of the new methods in the `User` model


![login-dialog-task27](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/login-dialog-task27.jpg)

## Result

Verify the result by running the unit tests or by using the login form and check the token in
the applications view -> localStore of the browser development tools.

<br>

**Before Login**


![before-login-task27](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/before-login-task27.jpg)


<br>

**After Login**


![result-loggedin-task27](https://github.com/mbachmann/angular-tutorial-2020/blob/master/assets/result-loggedin-task27.jpg)

<br>

## Hints

### Login Component

Generate the Component:

```
ng generate component component/login
```

The login component `/src/app/component/login/login.component.ts` uses the authentication service to login to the application.  
If the user is already logged in they are automatically redirected to the home page.

The `loginForm: FormGroup` object defines the form controls and validators,
and is used to access data entered into the form. The FormGroup class is part
of the `Angular Reactive Forms` module and is bound to the login template above
with the `[formGroup]="loginForm"` directive.

```typescript
import { Component, OnInit } from '@angular/core';
import { Router, ActivatedRoute } from '@angular/router';
import {AbstractControl, FormBuilder, FormGroup, Validators} from '@angular/forms';
import { first } from 'rxjs/operators';
import {AuthenticationService} from '../../shared/service/authentication.service';


@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.scss']
})
export class LoginComponent implements OnInit {

  loginForm: FormGroup;
  loading = false;
  submitted = false;
  returnUrl: string;
  error = '';

  constructor(
    private formBuilder: FormBuilder,
    private route: ActivatedRoute,
    public router: Router,
    private authenticationService: AuthenticationService
  ) {
    // redirect to home if already logged in
    if (this.authenticationService.currentUserValue) {
      if (this.authenticationService.currentUserValue.isLoggedIn()) {
        console.log('already logged in');
        this.router.navigate(['/']);
      }

    }
  }

  ngOnInit(): void {
    this.loginForm = this.formBuilder.group({
      username: ['', [Validators.required, Validators.minLength(2), Validators.maxLength(30)]],
      password: ['', [Validators.required, Validators.minLength(5), Validators.maxLength(30)]],
      rememberMe: true
    });

    // get return url from route parameters or default to '/'
    this.returnUrl = this.route.snapshot.queryParams['returnUrl'] || '/';
  }

  // convenience getter for easy access to form fields
  get loginCtrl(): { [p: string]: AbstractControl } { return this.loginForm.controls; }

  onSubmit(): void {
    this.submitted = true;

    // stop here if form is invalid
    if (this.loginForm.invalid) {
      return;
    }

    this.loading = true;
    this.authenticationService.login(this.loginCtrl.username.value, this.loginCtrl.password.value, this.loginCtrl.rememberMe.value)
      .pipe(first())
      .subscribe({
        next: () => {
          this.router.navigate([this.returnUrl]);
        },
        error: error => {
          this.error = error;
          this.loading = false;
        }
      });
  }
}

```


**Login Template**

The login component template contains a login form with username and password fields.
It displays validation messages for invalid fields when the submit button is clicked.
The form submit event is bound to the `onSubmit()` method of the login component.

The component uses reactive form validation to validate the input fields.


```html
<div class="col-md-6 offset-md-3 mt-5">
  <div class="alert alert-info">
    Username: admin, or user<br />
    Password:  admin, or user
  </div>
  <div class="card">
    <h4 class="card-header">Angular 10 <br>Auction Case Study</h4>
    <div class="card-body">
      <form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
        <div class="form-group">
          <label for="username">Username</label>
          <input type="text" autocomplete="username" formControlName="username" id="username" class="form-control" [ngClass]="{ 'is-invalid': submitted && loginCtrl.username.errors }" />
          <div *ngIf="submitted && loginCtrl.username.errors" class="invalid-feedback">
            <div *ngIf="loginCtrl.username.errors.required">Username is required</div>
          </div>
        </div>
        <div class="form-group">
          <label for="password">Password</label>
          <input type="password" autocomplete="current-password" formControlName="password" id="password" class="form-control" [ngClass]="{ 'is-invalid': submitted && loginCtrl.password.errors }" />
          <div *ngIf="submitted && loginCtrl.password.errors" class="invalid-feedback">
            <div *ngIf="loginCtrl.password.errors.required">Password is required</div>
          </div>
        </div>
        <div class="form-check">
          <input type="checkbox" name="rememberMe" id="rememberMe" formControlName="rememberMe" class="form-check-input" >
          <label class="login-checkbox" for="rememberMe">Remember Me</label>
        </div>
        <button [disabled]="loading || this.loginForm.invalid" class="btn btn-primary">
          <span *ngIf="loading" class="spinner-border spinner-border-sm mr-1"></span>
          Login
        </button>
        <div *ngIf="error" class="alert alert-danger mt-3 mb-0">{{error}}</div>
      </form>
    </div>
  </div>
</div>

```

**Login Style Sheet**

```css
.login-checkbox {
  padding-top: 4px;
}
```


**Unit Test**

The unit test is onyl checking, if the component can be instantiate.

```typescript
import { async, ComponentFixture, TestBed } from '@angular/core/testing';

import { LoginComponent } from './login.component';
import {RouterTestingModule} from '@angular/router/testing';
import {AuthenticationService} from '../../shared/service/authentication.service';
import {ReactiveFormsModule} from '@angular/forms';
import {HttpClientTestingModule} from '@angular/common/http/testing';
import {Router} from '@angular/router';


describe('LoginComponent', () => {
  let component: LoginComponent;
  let fixture: ComponentFixture<LoginComponent>;


  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
            {path: 'login', redirectTo: ''}]),
        ReactiveFormsModule,
        HttpClientTestingModule,
      ],
      declarations: [ LoginComponent ],
      providers: [
        AuthenticationService,

      ]
    })
    .compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(LoginComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});

```




## Refactor the Nav-bar Component

The nav-bar.component shall subscribe to the AuthenticationService. At receiving data we can extract the user name
and the isLoggedIn() information. With this information we can control the visibility of the links.

```typescript
import {Component, OnDestroy, OnInit} from '@angular/core';
import {AuthenticationService} from '../shared/service/authentication.service';
import {Subscription} from 'rxjs';
import {User} from '../shared/model/user';

@Component({
  selector: 'app-nav-bar',
  templateUrl: './nav-bar.component.html',
  styleUrls: ['./nav-bar.component.scss']
})
export class NavBarComponent implements OnInit, OnDestroy {

  private authenticationSubscription: Subscription;
  user: User;
  userName: string;
  isLoggedIn: boolean;

  constructor(private authenticationService: AuthenticationService) { }

  ngOnInit(): void {
    this.authenticationSubscription = this.authenticationService.currentUser
      .subscribe(user => {

        if (user) {
          this.user = user;
          this.userName = user.username;
          this.isLoggedIn = user.isLoggedIn();
        }

      });
  }

  ngOnDestroy(): void {
    if (this.authenticationSubscription) {
      this.authenticationSubscription.unsubscribe();
    }

  }

  onLogout(): void {
    this.authenticationService.logout();
    this.isLoggedIn = false;
  }

}

```

**HTML Template**

```html
<nav class="navbar navbar-expand-md navbar-dark bg-primary mb-4">
  <a href="/" class="navbar-brand">ZHAW ASE</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#auctionNavbar">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="navbar-collapse collapse justify-content-stretch" id="auctionNavbar">
    <ul class="navbar-nav">
      <li class="nav-item" [routerLinkActive]="['active']" [routerLinkActiveOptions]="{exact:true}">
        <a class="nav-link" routerLink="home"><i class="fa fa-fw fa-home"></i> Home </a>
      </li>
      <li class="nav-item -5" [routerLinkActive]="['active']" [routerLinkActiveOptions]="{exact:true}">
        <a class="nav-link" routerLink="auctions"><i class="fa fa-gavel"></i> Auctions</a>
      </li>
    </ul>
    <ul class="navbar-nav ml-auto">
      <li [hidden]="isLoggedIn"  class="nav-item">
        <a class="nav-link" routerLink="register"><i class="fa fa-fw fa-user-plus"></i> Sign-up</a>
      </li>
      <li [hidden]="isLoggedIn" class="nav-item">
        <a class="nav-link" routerLink="login"> <i class="fa fa-fw fa-sign-in"></i> Login</a>
      </li>
      <li [hidden]="!isLoggedIn" class="nav-item">
        <a class="nav-link" (click)="onLogout()"> <i class="fa fa-fw fa-sign-out"></i> Logout {{userName}}</a>
      </li>

    </ul>
  </div>
</nav>

```


**Style Sheet**

The style sheet was updated with the _cursor: pointer_ deklaration.

```css
.abs-center-x {
  position: absolute;
  left: 50%;
  transform: translateX(-50%);
}

.navbar-nav > li {
  float: left;
  position: relative;
}


.navbar-nav li {
  box-sizing: border-box;
  height: 30px;
  border-left: 1px solid #007bff;
  a:hover { background-color: #338bff !important; }
  cursor: pointer;
}

```

**Unit Test**

The unit test is only checking, if the component can be instantiate.

```typescript
import { async, ComponentFixture, TestBed } from '@angular/core/testing';

import { NavBarComponent } from './nav-bar.component';
import {HttpClientTestingModule} from '@angular/common/http/testing';
import {RouterTestingModule} from '@angular/router/testing';
import {AuthenticationService} from '../shared/service/authentication.service';

describe('NavBarComponent', () => {
  let component: NavBarComponent;
  let fixture: ComponentFixture<NavBarComponent>;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
          {path: 'login', redirectTo: ''}]),
        HttpClientTestingModule,
      ],
      declarations: [ NavBarComponent ],
      providers: [
        AuthenticationService,
      ]
    })
    .compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(NavBarComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});

```

## The User Class


The User Class gets some new functionality isLoggedIn(), extractTokenInfo(), isTokenExpired().

```typescript
import {decodeToken, Jwt} from '../helper/helper.jwt';


export class User {

  constructor(init?: Partial<User>) {
    Object.assign(this, init);
  }

  id?: number;
  username: string;
  password: string;
  firstName: string;
  lastName: string;
  email?: string;
  thresholdOpenPayment?: number;
  locked?: boolean;
  token?: string;
  refreshToken?: string;
  roles?: Array<string>;
  expires?: number;
  publicKey?: string;

  public isLoggedIn(): boolean {
    if (this.token) {
      this.extractTokenInfo();
      if ( !this.isTokenExpired() ) { return true; }
    }
    return false;
  }

  public extractTokenInfo(): void {
    const jwt = decodeToken(this.token);
    if (jwt instanceof Jwt) {
      this.expires = +JSON.stringify(jwt.getExpiration());
      this.roles = jwt.body['roles'];
    }
  }

  public isTokenExpired(): boolean {
    if (this.expires) {
      const expiresDate = new Date(this.expires * 1000);
      return expiresDate.getTime() - Date.now() <= 0;
    }
    return true;
  }
}

```

**Unit Test**

The new functionality is verified by some unit tests.

```typescript
import { TestBed } from '@angular/core/testing';
import {
  createRsaJwtToken,
  createTestRefreshToken,
} from '../helper/mock/jwt-backend.data';
import {User} from './user';
import {IJwtStdPayload} from '../helper/helper.jwt';
import {nowEpochSeconds} from '../helper/util';


describe('UserModel', () => {
  let user: User;
  let futureAdminUser: User;
  let pastAdminUser: User;

  const testFutureAdmin: Partial<User> = {
    id: 1,
    firstName: 'admin',
    lastName: 'admin',
    username: 'admin',
    password: 'admin',
    email: 'admin' + '@mail.com',
    thresholdOpenPayment: 1000,
    locked: false,
    token: createInFutureTestToken('admin'),
    refreshToken: createTestRefreshToken('admin'),
    expires: createInFutureExpiresDateTime()
  };

  const testPastAdmin: Partial<User> = {
    id: 1,
    firstName: 'admin',
    lastName: 'admin',
    username: 'admin',
    password: 'admin',
    email: 'admin' + '@mail.com',
    thresholdOpenPayment: 1000,
    locked: false,
    token: createInPastTestToken('admin'),
    refreshToken: createTestRefreshToken('admin'),
    expires: createInPastExpiresDateTime()
  };

  function createInFutureExpiresDateTime(): number {
    const exp = (nowEpochSeconds() + (60 * 60)) * 1000;
    return Math.floor(new Date(exp).getTime() / 1000);
  }

  function createInFutureTestToken(username: string): string {
    const roles: Array<string> = username === 'admin' ? ['admin', 'user'] : ['user'];
    const payLoad: IJwtStdPayload = {
      iat: 0,
      exp: createInFutureExpiresDateTime(),
      iss: '',
      aud: '',
      sub: username,
    };

    const claims = {
      roles: roles,
      accessToken: 'secretaccesstoken',
    };
    return createRsaJwtToken(payLoad, claims);

  }

  function createInPastExpiresDateTime(): number {
    const exp = (nowEpochSeconds() - (60 * 60)) * 1000;
    return Math.floor(new Date(exp).getTime() / 1000);
  }
  function createInPastTestToken(username: string): string {
    const roles: Array<string> = username === 'admin' ? ['admin', 'user'] : ['user'];
    const payLoad: IJwtStdPayload = {
      iat: 0,
      exp: createInPastExpiresDateTime(),
      iss: '',
      aud: '',
      sub: username,
    };

    const claims = {
      roles: roles,
      accessToken: 'secretaccesstoken',
    };
    return createRsaJwtToken(payLoad, claims);
  }

  beforeEach(() => {
    TestBed.configureTestingModule({});
    user = new User();
    futureAdminUser = new User(testFutureAdmin);
    pastAdminUser = new User(testPastAdmin);
  });

  it('should be created', () => {
    expect(user).toBeTruthy();
    expect(futureAdminUser).toBeTruthy();
    expect(pastAdminUser).toBeTruthy();
  });

  it('The user with not expired token should be logged in', () => {
    expect(futureAdminUser.isLoggedIn()).toBeTrue();
  });

  it('The user with the expired token should be logged out', () => {
    expect(pastAdminUser.isLoggedIn()).toBeFalse();

  });

  it('The empty user should be logged out', () => {
    expect(user.isLoggedIn()).toBeFalse();
  });

  it('The paritals initialization is working', () => {
    expect(futureAdminUser.username).toEqual('admin');
    futureAdminUser.extractTokenInfo();
    expect(futureAdminUser.roles[0]).toEqual('admin');
    expect(futureAdminUser.roles[1]).toEqual('user');
  });

});

```

## Refactor the Home Component

The home.component shall subscribe to the AuthenticationService. At receiving data we can extract the user name
and the isLoggedIn() information. With this information we can control the visibility of the button sign-up.

```typescript

import { Component, OnInit } from '@angular/core';
import {AuthenticationService} from '../shared/service/authentication.service';
import {Subscription} from 'rxjs';
import {User} from '../shared/model/user';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.scss']
})
export class HomeComponent implements OnInit, OnDestroy {

  private authenticationSubscription: Subscription;
  user: User;
  userName: string;
  isLoggedIn: boolean;

  constructor(private authenticationService: AuthenticationService) { }


  ngOnInit(): void {
    this.authenticationSubscription = this.authenticationService.currentUser
      .subscribe(user => {

        if (user) {
          this.user = user;
          this.userName = user.username;
          this.isLoggedIn = user.isLoggedIn();
        }

      });
  }
  ngOnDestroy(): void {
    if (this.authenticationSubscription) {
      this.authenticationSubscription.unsubscribe();
    }

  }

}

```

**The HTML Template**

The bike images shall be visible and the btn-primary button shall be visible depending on the isLoggedIn state.

```html
<div class="jumbotron">

  <h1>Welcome to Auction App</h1>

  <p>Tutorial for Angular 10 Frontend - Auction Case Study.</p>
  <a [hidden]="isLoggedIn" class="btn btn-lg btn-primary" routerLink="register" role="button">New User? Get started: sign-up</a>
</div>

<div class="container">
  <div class="row">
    <div class="col-sm">
      <div class="row justify-content-center">Box with hover effect</div>
      <div class="row justify-content-center">
        <div class="box boxsh row justify-content-center">
          <img class="boximage" src="../../assets/01-yamaha-blue.png"  alt="bike"/>
        </div>
      </div>
    </div>
    <div class="col-sm">
      <div class="row justify-content-center">Box with hover effect</div>
      <div class="row justify-content-center">
        <div class="box boxsh row justify-content-center">
          <img class="boximage" src="../../assets/02-yamaha-aquamarine.png"  alt="bike"/>
        </div>
      </div>
    </div>
    <div class="col-sm">
      <div class="row justify-content-center">Box with hover effect</div>
      <div class="row justify-content-center">
        <div class="box boxsh row justify-content-center">
          <img class="boximage" src="../../assets/03-yamaha-red.png"  alt="bike"/>
        </div>
      </div>
    </div>
    <div class="col-sm">
      <div class="row justify-content-center">Box with hover effect</div>
      <div class="row justify-content-center">
        <div class="box boxsh row justify-content-center">
          <img class="boximage" src="../../assets/01-yamaha-blue.png"  alt="bike"/>
        </div>
      </div>
    </div>
  </div>
</div>

<app-alert-test></app-alert-test>

```

**The CSS**

Some images were added and the style for the images adapted.

```css
$dark1: #000000;
$dark2: #212121;
$dark3: #303030;
$bg4: #929292;
$bg4: #f0f0f0;

.row {
  margin: 0.5rem;
}

.box {
  background: $bg4;
  border-radius: 0.3rem;
  height: 10rem;
  width: 10rem;
}

.card {
  background: $bg4;
  border: 0px;
  border-radius: 0.3rem;
  width: 100%;
}

.boxsh {
  box-shadow: 0 8px 16px 0 rgba(0,0,0,0.2), 0 6px 20px 0 rgba(0,0,0,0.19);
  transition: box-shadow 0.28s cubic-bezier(0.4, 0, 0.2, 1);
}

.boxsh:hover {
  box-shadow: 0 12px 16px 0 rgba(0,0,0,0.24),0 17px 50px 0 rgba(0,0,0,0.19);
}

.boximage {
  padding-top: 20px;
  width: 150px;
  height: 100px;
}
```

**The Unit Test**

The unit test is only checking, if the component can be instantiate.

```typescript
import { async, ComponentFixture, TestBed } from '@angular/core/testing';

import { HomeComponent } from './home.component';
import {RouterTestingModule} from '@angular/router/testing';
import {HttpClientTestingModule} from '@angular/common/http/testing';
import {AuthenticationService} from '../shared/service/authentication.service';

describe('HomeComponent', () => {
  let component: HomeComponent;
  let fixture: ComponentFixture<HomeComponent>;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
          {path: 'login', redirectTo: ''}]),
        HttpClientTestingModule,
      ],
      declarations: [HomeComponent],
      providers: [
        AuthenticationService,
      ]
    })
      .compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(HomeComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});

```

## Refactoring the App Module

The app.module.ts shall declare the LoginComponent and Import the ReactiveFormsModule.

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import {FormsModule, ReactiveFormsModule} from '@angular/forms';
import { HTTP_INTERCEPTORS, HttpClientModule } from '@angular/common/http';
import { AngularDateHttpInterceptorService, MockModule } from './shared/helper';

import { NavBarComponent } from './nav-bar/nav-bar.component';
import { HomeComponent } from './home/home.component';
import { AppRoutingModule } from './app-routing.module';
import { environment } from '../environments/environment';
import {AlertModule} from './shared/component/alert/alert.module';
import { AlertTestComponent } from './shared/component/alert-test/alert-test.component';
import { LoginComponent } from './component/login/login.component';

// import/use mock module only if configured (mock module will not be included in prod build!):
const mockModule = environment.useMockBackend ? [MockModule] : [];

@NgModule({
  declarations: [
    AppComponent,
    NavBarComponent,
    HomeComponent,
    AlertTestComponent,
    LoginComponent
  ],
  imports: [
    BrowserModule,
    FormsModule,
    ReactiveFormsModule,
    HttpClientModule,
    AppRoutingModule,
    AlertModule,
    ...mockModule
  ],
  providers: [
    {
      provide: HTTP_INTERCEPTORS,
      useClass: AngularDateHttpInterceptorService,
      multi: true
    },
  ],

  bootstrap: [AppComponent]
})
export class AppModule {}

```

## Refactoring the App Module Routing Module

The Routing Module shall contain the new login route.

```typescript
 import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import {HomeComponent} from './home/home.component';
import {LoginComponent} from './component/login/login.component';

const routes: Routes = [
  {
    path: 'home',
    component: HomeComponent
  }, {
    path: 'login',
    component: LoginComponent
  }, {
    path: 'auctions',
    loadChildren: () => import('./auction/auction.module').then(m => m.AuctionModule)
  }, {
    path: '',
    pathMatch: 'full',
    redirectTo: '/home'
  }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }

```

## Creating the Util File

The util.ts file shall be created at app/shared/helper. It shall contain some often used funtionality:

```typescript

export function init<T>(ctor: new () => T, props: Partial<T>): T {
  return Object.assign(new ctor(), props);
}

export function nowEpochSeconds(): number {
  return Math.floor(new Date().getTime() / 1000);
}

export function createExpiresDateTime(): number {
  const exp = (nowEpochSeconds() + (60 * 60)) * 1000;
  return Math.floor(new Date(exp).getTime() / 1000);
}

```

In order to use the new centralized functions, we shall refactor the imports of the following files:

- mock-backend-interceptor.service.ts
- jwt-backend.data.ts


**jwt-backend.data.ts**

Remove the functions nowEpochSeconds() and createExpiresDateTime().

```typescript

import {IJwtHeader, IJwtStdPayload, createToken, verifyToken} from '../helper.jwt';
import {User} from '../../model/user';
import {createExpiresDateTime} from '../util';

const issuer  = 'ZHAW';
const subject  = 'Auction-App';
const audience  = 'ASE2';

export const sharedSecret = 'sharedsecret';

export const privateKey =
  `-----BEGIN RSA PRIVATE KEY-----
MIIBOwIBAAJBAICVyX5OguWsNi8lxzDEtVbFLeuW5pmQVPKdOY3FPPTrofDeWYVy
bMT7/3fcyP+L/CH4T7z9suw4c4FBB2SOso8CAwEAAQJAbKinFdIYsSbevubItYB0
0PddP6lMAtbBwid0nEXhpgFKHpBW3xVn7wv1dmzya8O8t7KNhMI/529+ScJ1PLca
SQIhALpptXYzj/3b6sACfeFKbwooHMHPk3kdTrZymBmiz/azAiEAsJXX5jrnl4bF
GBUAyV8Fv0Yu+eFhA8IvdhiBzJD4orUCIQCQnsolNcOUUzVAWa6HRlP3MT9+LShg
Yhha+3R9Dw8AeQIhAK/EJseKoFTKF8q1tTe7dowCPuYIuTk1g2poUGKfdmz1AiBg
JhyKTosBk1OzKz5DWD6k11pA9qpAXcMmvpUUcduCVw==
-----END RSA PRIVATE KEY-----`;

export const publicKey =
  `-----BEGIN PUBLIC KEY-----
MFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAICVyX5OguWsNi8lxzDEtVbFLeuW5pmQ
VPKdOY3FPPTrofDeWYVybMT7/3fcyP+L/CH4T7z9suw4c4FBB2SOso8CAwEAAQ==
-----END PUBLIC KEY-----`;


const hmacHeader: IJwtHeader = {
  typ: 'JWT',
  alg: 'HS256'
};

const rsaHeader: IJwtHeader = {
  typ: 'JWT',
  alg: 'RS256'
};


export function createRsaJwtToken(payLoad: IJwtStdPayload, claims): string {
  return createToken(rsaHeader, payLoad, claims, privateKey);
}

export function createHmacJwtToken(payLoad: IJwtStdPayload, claims): string {
  return createToken(hmacHeader, payLoad, claims, sharedSecret);
}


export function verifyRsaJwtToken(token: string): boolean {
  return verifyToken(token, publicKey);
}

export function verifyHmacJwtToken(token: string): boolean {
  return verifyToken(token, sharedSecret);
}

export function createTestToken(username: string): string {
  const roles: Array<string> = username === 'admin' ? ['admin', 'user'] : ['user'];
  const payLoad: IJwtStdPayload = {
    iat: 0,
    exp: createExpiresDateTime(),
    iss: '',
    aud: '',
    sub: username,
  };

  const claims = {
    roles: roles,
    accessToken: 'secretaccesstoken',
  };
  return createRsaJwtToken(payLoad, claims);
  // console.log (verifyRsaJwtToken(token));
  // return token;
}

export function createTestRefreshToken(username: string): string {
  const payLoad: IJwtStdPayload = {
    iat: 0,
    exp: createExpiresDateTime(),
    iss: '',
    aud: '',
    sub: username,
  };
  const claims = {
    accessToken: 'secretaccesstoken',
  };
  return createRsaJwtToken(payLoad, claims);
  // console.log (verifyRsaJwtToken(token));
  // return token;
}


export class MockUser {
  id?: number;
  username: string;
  password: string;
  firstName: string;
  lastName: string;
  email?: string;
  thresholdOpenPayment?: number;
  locked?: boolean;
  tokens?: Array<string>;
  refreshTokens?: Array<string>;
  expires?: number;
}


export const mockAdminData: MockUser = {
  id: 1,
  firstName: 'admin',
  lastName: 'admin',
  username: 'admin',
  password: 'admin',
  email: 'admin' + '@mail.com',
  thresholdOpenPayment: 1000,
  locked: false,
  tokens: [createTestToken('admin')],
  refreshTokens: [createTestRefreshToken('admin')],
  expires: createExpiresDateTime()
};

export const mockUserData: MockUser = {
  id: 2,
  firstName: 'user',
  lastName: 'user',
  username: 'user',
  password: 'user',
  email: 'user' + '@mail.com',
  thresholdOpenPayment: 1000,
  locked: false,
  tokens: [createTestToken('user')],
  refreshTokens: [createTestRefreshToken('user')],
  expires: createExpiresDateTime()
};

export function createUser(mockUser: MockUser): User {
  const user = new User();
  user.id = mockUser.id;
  user.firstName = mockUser.firstName;
  user.lastName = mockUser.lastName;
  user.username = mockUser.username;
  user.password = mockUser.password;
  user.email = mockUser.email;
  user.thresholdOpenPayment = mockUser.thresholdOpenPayment;
  user.locked = mockUser.locked;
  if (mockUser.tokens) { user.token = mockUser.tokens[mockUser.tokens.length - 1]; }
  if (mockUser.refreshTokens) { user.refreshToken = mockUser.refreshTokens[mockUser.refreshTokens.length - 1]; }
  user.expires = mockUser.expires;
  return user;
}

export function createMockUser(user: User): MockUser {
  const mockUser = new MockUser();
  mockUser.id = user.id;
  mockUser.firstName = user.firstName;
  mockUser.lastName = user.lastName;
  mockUser.username = user.username;
  mockUser.password = user.password;
  mockUser.email = user.email;
  mockUser.thresholdOpenPayment = user.thresholdOpenPayment;
  mockUser.locked = user.locked;
  (user.token) ? mockUser.tokens.push(user.token) : mockUser.tokens = [];
  (user.refreshToken) ? mockUser.refreshTokens.push(user.refreshToken) : mockUser.refreshTokens = [];
  mockUser.expires = user.expires;
  return mockUser;
}

```

## Refactor the file app/shard/helper/index.ts

Remove the export helper.jwt from the file app/shard/helper/index.ts to avoid a circular dependency.

```typescript
export * from './helper.service';
export * from './base64url';
// export * from './helper.jwt';
export * from './mock/mock.module';
export * from './angular-date-http-interceptor.service';

```

Refactor the imports of the follwing files:

- mock-backend.interceptor.service.ts
- 


## Refactor the create-user.service

The User Model contains now some methods. This changes the way how to instantiate the User Object
from JSON data. The init method can be used to create a new user from a Partial<User> data.

```typescript
import {first} from 'rxjs/operators';
import {Injectable} from '@angular/core';
import {User} from '../model/user';
import {UserService} from '../service/user.service';
import {init} from './util';

@Injectable({providedIn: 'root'})
export class CreateUserService {

  constructor(
    // private router: Router,
    private userService: UserService
  ) {
  }

  private registerUser(user: User): void {

    this.userService.register(user)
      .pipe(first())
      .subscribe(
        data => {},
        error => {}
      );
  }

  checkAndRegisterUser(userName): void {

    const users = JSON.parse(localStorage.getItem('users')) || [];
    let user: User = users.find(x => x.username === userName );
    if (users.length === 0 || !user) {
      // user not yet in localStorage
      user = init(User, {
        firstName: userName,
        lastName: userName,
        username: userName,
        password: userName,
        email: userName + '@mail.com',
        thresholdOpenPayment: 1000,
        locked: false,
        token: null,
        refreshToken: null,
        expires: null
      });
      this.registerUser(user);
    }
  }

  /**
   * Creates default users for test purposes
   * Used only in development environment
   */
  createDefaultUsers(): void {
    this.checkAndRegisterUser('admin');
    this.checkAndRegisterUser('user');
  }

}

```


## Refactor the authentication.service

The authentication.service shall be refactored to remove the functionality, which has been moved to the user class.

```typescript
import {Injectable} from '@angular/core';
import {Router} from '@angular/router';
import {HttpClient, HttpHeaders} from '@angular/common/http';
import {BehaviorSubject, Observable} from 'rxjs';
import {map, retry} from 'rxjs/operators';
import {User} from '../model/user';
import {environment} from '../../../environments/environment';
import {JwtTokenService} from './jwt-token.service';
import {BrowserStorageService} from './browser-storage.service';
import {init} from '../helper/util';


@Injectable({providedIn: 'root'})
export class AuthenticationService {
  private currentUserSubject: BehaviorSubject<User>;
  public currentUser: Observable<User>;
  private authApiUrl: string;
  private refreshTokenTimeout;

  constructor(
    private browserStorageService: BrowserStorageService,
    private http: HttpClient,
    private router: Router,
    private tokenService: JwtTokenService
  ) {
    this.authApiUrl = environment.endpoints.backendAuthUrl;

    // Check localstore or sessionstore
    if (!browserStorageService.getItem('currentUser'))  {
      browserStorageService.rememberMe = true;
    }
    const user: User = init(User, JSON.parse(browserStorageService.getItem('currentUser')));
    this.currentUserSubject = new BehaviorSubject<User>(user);
    this.currentUser = this.currentUserSubject.asObservable();
  }

  public get currentUserValue(): User {
    return this.currentUserSubject.value;
  }

  login(username: string, password: string, rememberMe = true): Observable<any> {

    const data = {
      username: username,
      password: password
    };
    const httpOptions = {
      headers: new HttpHeaders({'Content-Type': 'application/json'}),
      observe: 'response' as 'response'
    };
    return this.http.post<any>(`${this.authApiUrl}/users/authenticate`, data, httpOptions)
      .pipe(
        map(response => {
        const user = response.body;
        if (this.tokenService.verifyToken(user.token, user.publicKey)) {
          this.browserStorageService.rememberMe = rememberMe;
          return this.saveUser(user);
        }
      }),
        retry(2)
    );
  }


  logout(): void {
    // remove user from local storage and set current user to null
    this.browserStorageService.removeItem('currentUser');
    this.currentUserSubject.next(null);
    this.stopRefreshTokenTimer();
    this.router.navigate(['/login']); // is needed after we have a login dialog
  }

  getBasicAuthHeader(username: string, password: string): string {
    return `Basic ${btoa(username + ':' + password)}`;
  }

  refreshToken(): Observable<User> {

    const jwtToken = this.currentUserSubject.value.token;
    const httpOptions = {
      headers: new HttpHeaders({
        'Content-Type': 'application/json',
        Authorization: 'Bearer ' + jwtToken
      }), observe: 'response' as 'response'
    };

    const data = {
      username: this.currentUserValue.username,
      refreshToken: this.currentUserValue.refreshToken
    };

    return this.http.post<any>(`$${this.authApiUrl}/users/refresh_token`, data, httpOptions)
      .pipe(map(response => {
        console.log(response);
        const user = response.body;
        if (this.tokenService.verifyToken(user.token, user.publicKey)) {
          return this.saveUser(user);
        } else {
          console.log('refresh token not successful');
        }
      }));
  }

  private startRefreshTokenTimer(): void {

    // set a timeout to refresh the token a minute before it expires
    const expires = new Date(this.currentUserValue.expires * 1000);
    const timeout = expires.getTime() - Date.now() - (60 * 1000); // debug 59 minutes before (every minute a new token)
    this.refreshTokenTimeout = setTimeout(() => this.refreshToken().subscribe(), timeout);
  }

  private stopRefreshTokenTimer(): void {
    clearTimeout(this.refreshTokenTimeout);
  }

  private saveUser(user: User): User {

    user.extractTokenInfo();
    this.browserStorageService.setItem('currentUser', JSON.stringify(user));
    this.currentUserSubject.next(user);
    this.startRefreshTokenTimer();
    return user;
  }

}

```


**The refactored Unit Test**

```typescript
import {inject, TestBed} from '@angular/core/testing';

import { AuthenticationService } from './authentication.service';
import { RouterTestingModule } from '@angular/router/testing';
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { HTTP_INTERCEPTORS } from '@angular/common/http';
import { MockBackendInterceptor } from '../helper/mock/mock-backend-interceptor.service';
import { CreateUserService } from '../helper/create-user.service';
import {decodeToken, Jwt, verifyToken} from '../helper/helper.jwt';

describe('AuthenticationService', () => {
  let service: AuthenticationService;
  let singletonService: AuthenticationService;
  let userService: CreateUserService;

  beforeEach(() => {

    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
          {path: 'login', redirectTo: ''}]),
        HttpClientTestingModule,

      ],
      providers: [
        AuthenticationService,
        CreateUserService,
        {
          provide: HTTP_INTERCEPTORS,
          useClass: MockBackendInterceptor,
          multi: true
        }
      ]
    });
    service = TestBed.inject(AuthenticationService);
    userService = TestBed.inject(CreateUserService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('Service injected via inject(...) and TestBed.inject(...) should be the same instance',
    inject([AuthenticationService], (injectService: AuthenticationService) => {
      expect(injectService).toBe(service);
    })
  );

  it('should authenticate an admin', (done) => {
    service.login('admin', 'admin').subscribe(
      (data) => {
        console.log('authenticateResponse', data, service.currentUserValue);
        expect(service.currentUserValue.username).toBe('admin');
        // use the same service for further tests
        singletonService = service;
        checkTheTokens();
        checkTheRoles(['admin', 'user']);
        checkCurrentUserStoreExist();
        done();
      },
    (err) => {
      console.log('authenticateResponse', err);
      fail();
      done();
    }, () => {
      // console.log('Test complete');
      done();
    });
  });

  it('should refresh a token', (done) => {
    const oldRefreshToken = singletonService.currentUserValue.refreshToken;
    singletonService.refreshToken().subscribe(
      (data) => {
        console.log('refreshTokenResponse', data, service.currentUserValue);
        expect(singletonService.currentUserValue.username).toBe('admin');
        const newRefreshToken = singletonService.currentUserValue.refreshToken;
        expect(newRefreshToken).not.toEqual(oldRefreshToken);
        checkTheTokens();
        checkTheRoles(['admin', 'user']);
        checkCurrentUserStoreExist();
        done();
      },
      (err) => {
        console.log('authenticateResponse', err);
        fail();
        done();
      }, () => {
        // console.log('Test complete');
        done();
      });
  });

  it('should logout', (done) => {
    singletonService.logout();
    expect(singletonService.currentUserValue).toBeNull();
    checkCurrentUserStoreNotExist();
    done();
  });

  function checkCurrentUserStoreExist(): void {
     expect(localStorage.getItem('currentUser')).toBeTruthy();
  }

  function checkCurrentUserStoreNotExist(): void {
    expect(localStorage.getItem('currentUser')).toBeFalsy();
  }

  function checkTheTokens(): void {

    const refreshToken = decodeToken(singletonService.currentUserValue.refreshToken);
    if (refreshToken instanceof Jwt) {
      expect(verifyToken(singletonService.currentUserValue.refreshToken, singletonService.currentUserValue.publicKey)).toBeTrue();
      expect(refreshToken.body.sub).toEqual(singletonService.currentUserValue.username);
    }
    const token = decodeToken(singletonService.currentUserValue.token);
    if (token instanceof Jwt) {
      expect(verifyToken(singletonService.currentUserValue.token, singletonService.currentUserValue.publicKey)).toBeTrue();
      expect(token.body.sub).toEqual(singletonService.currentUserValue.username);
    }
  }

  function checkTheRoles(checkRoles: Array<string>): void {
    singletonService.currentUserValue.roles.forEach(role => {
      expect(checkRoles.includes(role)).toBeTrue();
    });
  }

});

```

## Check the Linter

The linting shall not show any errors.

## Check the Unit Tests

The unit tests shall run without any errors
