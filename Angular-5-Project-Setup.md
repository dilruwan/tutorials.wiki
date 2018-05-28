Prerequisites

    nodejs > 8
    npm > 6
    Angular Cli
        npm install -g @angular/cli (may be sudo required)
        Test ng

References
    https://angular.io/
    http://getbootstrap.com/docs/3.3/
    https://fontawesome.com/v4.7.0/get-started/

Setup new project <ng new PROJECT_NAME>
    ng new client

    cd client

    >>>>>>>>>>>>>>>>>>> OPTIONAL >>>>>>>>>>>>>>>>>>>
    Update the angular CLI to latest to avoid version related issues:
    npm install --save-dev @angular/cli@latest
    <<<<<<<<<<<<<<<<<<<          <<<<<<<<<<<<<<<<<<<

    ng serve
    =>> http://localhost:4200

    ng serve --host 0.0.0.0 --port 4201
    =>> http://localhost:4201

    Alternative start app
    npm start

Bootstrap Installation

    npm install bootstrap@3 jquery --save

Font awesome Installation

    npm install font-awesome --save

Link these files to client. and add file paths to the styles and scripts array.
    // client/.angular-cli.json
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

Add body padding to avoid overlapping of our fixed header
    // client/src/styles.css
    body {
        padding-top: 50px;
    }

Add navbar and a bootstrap container in app.component.html

Router outlet

    tell the router where to display the component. To do this, you can add a <router-outlet> element at the end of the template. RouterOutlet is one of the directives provided by the RouterModule

    // client/src/app/app.component.html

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

Create home component

    ng g component home

Create notice list component

    ng g component notice/notice-list

Routing

    The app routing file defines the routes of the application, each route contains a path and associated component.

    It’s a good idea to refactor the routing configuration into its own class. We will also create an app-routing.module.ts file as a sibling to app.module.ts and add the following code in app-routing.module.ts :

    // client/src/app/app-routing.module.ts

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

Update AppModule

    // client/src/app/app.module.ts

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

import HttpModule on app.module.ts

    import { HttpModule } from '@angular/http'; 

    imports: [
        ....
        HttpModule
    ]

Notice Service

    Import notice.service in app.module.ts
    // client/src/app/app.module.ts

    import { NoticeService } from './notice/notice.service';

    @NgModule({
        ...
        providers: [ NoticeService ],


    Create notice.service 
    // client/src/app/notice/notice.service.ts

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

    Use notice.service.ts on notice-list.component.ts
    // client/src/app/notice/notice-list/notice-list.component.ts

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

>>>>>>>>>>>>>>>>>>>>>>>>> Optional Notice Service >>>>>>>>>>>>>>>>>>>>>>>>>
Load notice list from server
    // client/src/app/notice/notice-list/notice-list.component.ts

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
<<<<<<<<<<<<<<<<<<<<<<<<       <<<<<<<<<<<<<<<<<<<<<<<<

Notice list view
    // client/src/app/notice/notice-list/notice-list.component.html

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

styles
    // client/src/app/notice/notice-list/notice-list.component.css

    .list-item {
        text-decoration: none;
        color: #676767;
        border-bottom: 1px solid #d8d8d8;
    }

    .list-item:hover {
        background-color: #f1f1f1;
    }

// ----------------------------------------------------------------------------

View, Edit Notice form

    ng g component notice/notice

    Update client/src/app/app-routing.module.ts with routing

    import { NoticeComponent } from './notice/notice/notice.component';

    const routes: Routes = [
        ...
        { path: 'notices/:id', component: NoticeComponent }

Model Driven Form

    import ReactiveFormsModule from @angular/forms 

    // app/app.module.ts

    import { ReactiveFormsModule } from '@angular/forms';

    imports: [
        ...
        ReactiveFormsModule
    ]

In notice.component.ts
import few modules for the model driven form.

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

        constructor(private route: ActivatedRoute, private noticeService: NoticeService) { }

        ngOnInit() {
            this.noticeId = this.route.snapshot.paramMap.get('id'));

            this.formdata = new FormGroup({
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
            console.log(data);
        }
    }

Form ui - notice.component.html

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

Add Add Notice button on notice-list

    // notice/notice-list/notice-list.component.html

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


notice.service.ts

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

            if (data.id == 'new') { // Create Notice
                console.log('SSS', data);
                let req = {
                    method: 'POST',
                    url: this.apiUrl + '/notices',
                    headers: {
                        'Content-Type': 'application/json',
                        'Access-Control-Allow-Origin': '*'
                    },
                    data: JSON.stringify(data)
                }

                let headers = new Headers({ 'Content-Type': 'application/json' });
                let options = new RequestOptions({ headers: headers });
                return this.http.post(this.apiUrl + '/notices', data, options)
                    .toPromise()
                    .then(this.handleData)
                    .catch(this.handleError)
            }

            console.log('TTTT', data);

            // Update notice
            return this.http.put(this.apiUrl + '/notices/' + data.id, data)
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

notice.component.ts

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
            this.noticeService.saveNotice(data)
            this.noticeService.saveNotice(data).then(response => {
                // Success redirect to notice list
                console.log('response', response);
            });
            console.log(data);
        }
    }











