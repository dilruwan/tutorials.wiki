### Prerequisites

    nodejs > 8
    npm > 6
    Angular Cli
        npm install -g @angular/cli (may be sudo required)
        Test ng

###### References
    https://angular.io/
    http://getbootstrap.com/docs/3.3/
    https://fontawesome.com/v4.7.0/get-started/

Setup new project <ng new PROJECT_NAME>
    ng new client

    ----------------- OPTIONAL ------------------
    If angular cli is latest version and install angular 6: update package.json
    ```json
        {
            "name": "client",
            "version": "0.0.1",
            "author": "Dilruwan Wijesinghe <dilruwanwijesinghe@gmail.com>",
            "license": "MIT",
            "scripts": {
                "ng": "ng",
                "start": "webpack-dev-server --port=4200",
                "build": "webpack",
                "test": "karma start ./karma.conf.js",
                "lint": "ng lint",
                "e2e": "protractor ./protractor.conf.js",
                "pree2e": "webdriver-manager update --standalone false --gecko false --quiet"
            },
            "private": true,
            "dependencies": {
                "@angular/animations": "^5.2.0",
                "@angular/common": "^5.2.0",
                "@angular/compiler": "^5.2.0",
                "@angular/core": "^5.2.0",
                "@angular/forms": "^5.2.0",
                "@angular/http": "^5.2.0",
                "@angular/platform-browser": "^5.2.0",
                "@angular/platform-browser-dynamic": "^5.2.0",
                "@angular/router": "^5.2.0",
                "bootstrap": "^3.3.7",
                "core-js": "^2.4.1",
                "font-awesome": "^4.7.0",
                "jquery": "^3.3.1",
                "rxjs": "^5.5.6",
                "zone.js": "^0.8.19"
            },
            "devDependencies": {
                "@angular-devkit/core": "0.3.2",
                "@angular/cli": "~1.7.4",
                "@angular/compiler-cli": "^5.2.0",
                "@angular/language-service": "^5.2.0",
                "@ngtools/webpack": "1.10.2",
                "@types/jasmine": "~2.8.3",
                "@types/jasminewd2": "~2.0.2",
                "@types/node": "~6.0.60",
                "autoprefixer": "^7.2.3",
                "circular-dependency-plugin": "^4.2.1",
                "codelyzer": "^4.0.1",
                "copy-webpack-plugin": "~4.4.1",
                "file-loader": "^1.1.5",
                "html-webpack-plugin": "^2.29.0",
                "istanbul-instrumenter-loader": "^3.0.0",
                "jasmine-core": "~2.8.0",
                "jasmine-spec-reporter": "~4.2.1",
                "json-loader": "^0.5.7",
                "karma": "~2.0.0",
                "karma-chrome-launcher": "~2.2.0",
                "karma-coverage-istanbul-reporter": "^1.2.1",
                "karma-jasmine": "~1.1.0",
                "karma-jasmine-html-reporter": "^0.2.2",
                "less-loader": "^4.0.5",
                "postcss-import": "^11.0.0",
                "postcss-loader": "^2.0.10",
                "postcss-url": "^7.1.2",
                "protractor": "~5.1.2",
                "raw-loader": "^0.5.1",
                "sass-loader": "^6.0.6",
                "style-loader": "^0.19.1",
                "stylus-loader": "^3.0.1",
                "ts-node": "~4.1.0",
                "tslint": "~5.9.1",
                "typescript": "~2.5.3",
                "uglifyjs-webpack-plugin": "^1.1.8",
                "url-loader": "^0.6.2",
                "webpack": "~3.11.0",
                "webpack-dev-server": "~2.11.0",
                "yaml-loader": "^0.5.0"
            }
        }
    ```

    cd client

    -------------------- OPTIONAL --------------------
    Update the angular CLI to latest to avoid version related issues:
    npm install --save-dev @angular/cli@latest
    -------------------- END --------------------

    ng serve
    =>> http://localhost:4200

    ng serve --host 0.0.0.0 --port 4201
    =>> http://localhost:4201

    Alternative start app
    npm start

##### Bootstrap Installation

    npm install bootstrap@3 jquery --save

##### Font awesome Installation

    npm install font-awesome --save

Link these files to client. and add file paths to the styles and scripts array.
    // client/.angular-cli.json
```ts
    ....
    "styles": [
        "styles.css",
        "../node_modules/bootstrap/dist/css/bootstrap.min.css",
        "../node_modules/font-awesome/css/font-awesome.min.css"
    ],
    "scripts": [
        "../node_modules/jquery/dist/jquery.min.js",
        "../node_modules/bootstrap/dist/js/bootstrap.min.js"
    ],
    ....
```
Add body padding to avoid overlapping of our fixed header
// client/src/styles.css
```css
    body {
        padding-top: 50px;
    }
```
Add navbar and a bootstrap container in app.component.html

##### Router outlet

    tell the router where to display the component. To do this, you can add a <router-outlet> element at the end of the template. RouterOutlet is one of the directives provided by the RouterModule

// client/src/app/app.component.html
```html
    <nav class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#navbar" aria-expanded="false" aria-controls="navbar">
                    <span class="sr-only">Toggle navigation</span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" routerLink="/home">Project name</a>
            </div>
            <div id="navbar" class="collapse navbar-collapse">
                <ul class="nav navbar-nav">
                    <li class="active"><a routerLink="/home">Home</a></li>
                    <li><a routerLink="/notices">Notices</a></li>
                </ul>
                <ul class="nav navbar-nav navbar-right">
                    <li><a href="#login"><i class="fa fa-sign-in" aria-hidden="true"></i> Login</a></li>
                    <li class="dropdown">
                        <a href="#" class="dropdown-toggle" data-toggle="dropdown" role="button" aria-haspopup="true" aria-expanded="false">Admin <span class="caret"></span></a>
                        <ul class="dropdown-menu">
                            <li><a href="#">Profile</a></li>
                            <li><a href="#">Settings</a></li>
                            <li role="separator" class="divider"></li>
                            <li><a href="#">Logout</a></li>
                        </ul>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <div class="container">
        <router-outlet></router-outlet>
    </div>
```

------------------- OPTIONAL -------------------
Alternative app page (no menu items)
```html
    <nav class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <a class="navbar-brand" routerLink="/">Book Catalogue</a>
            </div>
        </div>
    </nav>

    <div class="container">
        <router-outlet></router-outlet>
    </div>
```
------------------- END -------------------

##### Create home component

    ng g component home

##### Create notice list component

    ng g component notice/notice-list

##### Routing

    The app routing file defines the routes of the application, each route contains a path and associated component.

    It’s a good idea to refactor the routing configuration into its own class. We will also create an app-routing.module.ts file as a sibling to app.module.ts and add the following code in app-routing.module.ts :

// client/src/app/app-routing.module.ts
```ts
    import { NgModule } from '@angular/core';
    import { RouterModule, Routes } from '@angular/router';

    import { HomeComponent } from './home/home.component';
    import { NoticeListComponent } from './notice/notice-list/notice-list.component';

    const routes: Routes = [
        { path: '', redirectTo: '/home', pathMatch: 'full' },
        { path: 'home', component: HomeComponent },
        { path: 'notices', component: NoticeListComponent }
    ];

    @NgModule({
        imports: [
            RouterModule.forRoot(
                routes,
                { enableTracing: true }
            )
        ],
        exports: [
            RouterModule
        ]
    })

    export class AppRoutingModule {}
```

------------------- OPTIONAL -------------------
Alternative app-routing.module.ts (no home page)
```ts
    import { NgModule } from '@angular/core';
    import { RouterModule, Routes } from '@angular/router';

    import { BookListComponent } from './book/book-list/book-list.component';
    import { BookComponent } from './book/book/book.component';

    const routes: Routes = [
        { path: '', redirectTo: '/books', pathMatch: 'full' },
        { path: 'books', component: BookListComponent },
        { path: 'books/:id', component: BookComponent }
    ];

    @NgModule({
        imports: [
            RouterModule.forRoot(
                routes,
                { enableTracing: true }
            )
        ],
        exports: [
            RouterModule
        ]
    })

    export class AppRoutingModule {}
```

Update AppModule

// client/src/app/app.module.ts
```ts
    import { BrowserModule } from '@angular/platform-browser';
    import { NgModule } from '@angular/core';
    import { HttpModule } from '@angular/http';

    import { AppComponent } from './app.component';
    import { HomeComponent } from './home/home.component';
    import { NoticeListComponent } from './notice/notice-list/notice-list.component';

    import { AppRoutingModule } from './app-routing.module';

    @NgModule({
        declarations: [
            AppComponent,
            HomeComponent,
            NoticeListComponent
        ],
        imports: [
            BrowserModule,
            AppRoutingModule,
            HttpModule
        ],
        providers: [],
        bootstrap: [ AppComponent ]
    })
    export class AppModule { }
```
import HttpModule on app.module.ts
```ts
    import { HttpModule } from '@angular/http'; 
    
    ...
    imports: [
        ....
        HttpModule
    ]
```
Notice Service

    Import notice.service in app.module.ts
    // client/src/app/app.module.ts
```ts
    import { NoticeService } from './notice/notice.service';

    @NgModule({
        ...
        providers: [ NoticeService ],
```
Create notice.service 
// client/src/app/notice/notice.service.ts
```ts
    import { Injectable } from '@angular/core';
    import { Headers, Http } from '@angular/http';

    import 'rxjs/add/operator/toPromise';

    @Injectable()
    export class NoticeService {
        // TODO: this should goto config file
        private apiUrl = 'http://localhost:8000/api';

        constructor(private http: Http) { }

        getNotices(): Promise<any> {
            let url = this.apiUrl + '/notices';
            return this.http.get(url)
                .toPromise()
                .then(this.handleData)
                .catch(this.handleError)
        }

        getNotice(id:integer): Promise<any> {
            return this.http.get(this.apiUrl + '/notices/' + id)
                .toPromise()
                .then(this.handleData)
                .catch(this.handleError)
        }

        private handleData(res: any) {
            let response = res.json();
            return response || {};
        }

        private handleError(error: any): Promise<any> {
            console.error('Error!', error);
            return Promise.reject(error.message || error);
        }
    }
```

Use notice.service.ts on notice-list.component.ts

// client/src/app/notice/notice-list/notice-list.component.ts
```ts
    import { Component, OnInit } from '@angular/core';
    import { NoticeService } from '../notice.service';

    @Component({
        selector: 'app-notice-list',
        templateUrl: './notice-list.component.html',
        styleUrls: ['./notice-list.component.css']
    })

    export class NoticeListComponent implements OnInit {

        constructor(private noticeService: NoticeService) { }

        notices:any[] = [];

        ngOnInit(): void {
            this.noticeService.getNotices().then(response => this.notices = response.data)
        }
    }
```

--------------------- Optional Notice Service ---------------------

Load notice list from server

// client/src/app/notice/notice-list/notice-list.component.ts
```ts
    import { Component, OnInit } from '@angular/core';
    import { Http } from '@angular/http';
    import 'rxjs/add/operator/map';

    @Component({
        selector: 'app-notice-list',
        templateUrl: './notice-list.component.html',
        styleUrls: ['./notice-list.component.css']
    })

    export class NoticeListComponent implements OnInit {

        constructor(private http: Http) { }

        notices = [];

        ngOnInit() {
            // server url should be moved to config
            const url = "http://localhost:8000/api";
            this.http.get(url + "/notices").map((response) => 
                response.json()
            ).subscribe((data) => {
                this.displaydata(data.data);
            })
        }

        displaydata(data) {
            this.notices = data;
        }
    }
```
--------------------- END ---------------------

Notice list view

// client/src/app/notice/notice-list/notice-list.component.html
```html
    <a *ngFor="let notice of notices" [routerLink]="['/notices', notice.id]">
        <div class="row list-item">
            <div class="col-sm-12">
                <h3 class="title">{{ notice.title }}</h3>
                <p>{{ notice.description && notice.description.length < 100 ? notice.description : notice.description.substring(0, 200) + ' Cont...' }}</p>
                <span class="muted-text">Last updated at {{ notice.updated_at }}</span>
            </div>
        </div>
    </a>

    <div *ngIf="notices.length <= 0" class="not-available">
        <div align="center" class="alert alert-info" role="alert">
            <strong>No Notices Available</strong>
        </div>
    </div>
```
styles

// client/src/app/notice/notice-list/notice-list.component.css
```css
    .list-item {
        text-decoration: none;
        color: #676767;
        border-bottom: 1px solid #d8d8d8;
    }

    .list-item:hover {
        background-color: #f1f1f1;
    }
```

##### View, Edit Notice form

    ng g component notice/notice

Update client/src/app/app-routing.module.ts with routing
```ts
    import { NoticeComponent } from './notice/notice/notice.component';

    const routes: Routes = [
        ...
        { path: 'notices/:id', component: NoticeComponent }
```
##### Model Driven Form

    import ReactiveFormsModule from @angular/forms 

// app/app.module.ts
```ts
    import { ReactiveFormsModule } from '@angular/forms';

    imports: [
        ...
        ReactiveFormsModule
    ]
```

In notice.component.ts
import few modules for the model driven form.
```ts
    import { Component, OnInit } from '@angular/core';
    import { FormGroup, FormControl } from '@angular/forms';
    import { ActivatedRoute } from '@angular/router';
    import { NoticeService } from '../notice.service';

    @Component({
        selector: 'app-notice',
        templateUrl: './notice.component.html',
        styleUrls: ['./notice.component.css']
    })
    export class NoticeComponent implements OnInit {

        noticeId;
        formdata;
        isSaving = false;

        constructor(private route: ActivatedRoute, private noticeService: NoticeService) { }

        ngOnInit() {
            this.noticeId = this.route.snapshot.paramMap.get('id');

            this.formdata = new FormGroup({
                id: new FormControl("new"),
                title: new FormControl(""),
                description: new FormControl("")
            });

            if (this.noticeId == 'new') {
                return;
            }

            this.noticeService.getNotice(this.noticeId).then(response => {
                let notice = response.data;
                this.formdata = new FormGroup({
                    id: new FormControl(notice.id),
                    title: new FormControl(notice.title),
                    description: new FormControl(notice.description)
                });
                return;
            });
        }

        onClickSubmit(data) {
            if (this.isSaving) {
                return;
            }

            this.isSaving = true;

            // TODO: Validation

            this.noticeService.saveNotice(data).then(response => {
                // Success redirect to notice list
                console.log('response', response);
            });
        }
    }
```

Update notice.service.ts with save notice method
```ts
    import { Injectable } from '@angular/core';
    import { Headers, Http, RequestOptions } from '@angular/http';

    import 'rxjs/add/operator/toPromise';

    @Injectable()
    export class NoticeService {
        // TODO: this should goto config file
        private apiUrl = 'http://localhost:8000/api';

        constructor(private http: Http) { }

        /**
         * Get notice list
         */
        getNotices(): Promise<any> {
            let url = this.apiUrl + '/notices';
            return this.http.get(url)
                .toPromise()
                .then(this.handleData)
                .catch(this.handleError)
        }

        /**
         * Get notice
         */
        getNotice(id:number): Promise<any> {
            return this.http.get(this.apiUrl + '/notices/' + id)
                .toPromise()
                .then(this.handleData)
                .catch(this.handleError)
        }

        /**
         * Save notice
         * Both create & update notice has been handled
         */
        saveNotice(data:any): Promise<any> {
            if (!data) {
                return;
            }

            let payload = {data: data}
            let headers = new Headers({ 'Content-Type': 'application/json' });
            let options = new RequestOptions({ headers: headers });

            if (data.id == 'new') { // Create Notice
                let url = `${this.apiUrl}/notices`;
                return this.http.post(this.apiUrl + '/notices', payload, options)
                    .toPromise()
                    .then(this.handleData)
                    .catch(this.handleError)
            }

            // Update notice
            let url = `${this.apiUrl}/notices/${data.id}`;
            return this.http.put(this.apiUrl + '/notices/' + data.id, payload, options)
                .toPromise()
                .then(this.handleData)
                .catch(this.handleError)
        }

        private handleData(res: any) {
            let response = res.json();
            return response || {};
        }

        private handleError(error: any): Promise<any> {
            console.error('Error!', error);
            return Promise.reject(error.message || error);
        }
    }
```

Form ui - notice.component.html
```html
    <div class="container">
        <h4>Notice: {{ formdata.value.title }}</h4>

        <div class="row">
            <div class="col-sm-12">
                <form class="form-horizontal" [formGroup]="formdata" (ngSubmit) = "onClickSubmit(formdata.value)">
                    <div class="form-group">
                        <label for="title" class="col-sm-3 control-label">Title</label>
                        <div class="col-sm-9">
                            <input type="text" class="form-control" placeholder="Title" formControlName="title">
                        </div>
                    </div>

                    <div class="form-group">
                        <label for="description" class="col-sm-3 control-label">Description</label>
                        <div class="col-sm-9">
                            <textarea class="form-control" rows="2" placeholder="Description" formControlName="description"></textarea>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <div class="col-sm-offset-3 col-sm-9">
                            <button type="submit" class="btn btn-primary">
                                <i class="fa fa-save"></i>
                                Save
                            </button>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </div>
```

Add Add Notice button on notice-list

// notice/notice-list/notice-list.component.html
```html
    <div class="row">
        <a class="btn btn-primary pull-right" routerLink="/notices/new">Add Notice</a>
    </div>

    <a *ngFor="let notice of notices" [routerLink]="['/notices', notice.id]">
        <div class="row list-item">
            <div class="col-sm-12">
                <h3 class="title">{{ notice.title }}</h3>
                <p>{{ notice.description && notice.description.length < 100 ? notice.description : notice.description.substring(0, 200) + ' Cont...' }}</p>
                <span class="muted-text">Last updated at {{ notice.updated_at }}</span>
            </div>
        </div>
    </a>

    <div *ngIf="notices.length <= 0" class="not-available">
        <div align="center" class="alert alert-info" role="alert">
            <strong>No Notices Available</strong>
        </div>
    </div>
```
#### Redirect to notices when saving success

// app-routing.module.ts
```ts
const routes: Routes = [
    ...
    { path: '', redirectTo: '/notices', pathMatch: 'full' },
];
```

// notice.component.ts
```ts
import { Router } from '@angular/router';
// import { ActivatedRoute, Router } from '@angular/router';
...

constructor(public router: Router) { }
// constructor(private route: ActivatedRoute, private noticeService: NoticeService, public router: Router) { }

...
this.router.navigate(['notices']);
```