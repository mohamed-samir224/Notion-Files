# Angular Revision

- Difference Between (ClassBinding) vs(ngClass) ==> the same Consept for Stylebindin &ngstyle
    
    Both class binding and ngClass are used to manipulate CSS classes in Angular applications, but they serve different purposes:
    
    Class binding [class.className]="expression" is ideal for conditionally applying a **single class** based on a boolean expression. It's more performant and cleaner for simple cases.
    
    While ngClass directive is better for managing multiple classes simultaneously, accepting objects, arrays, or strings. It's more powerful for complex class manipulation scenarios where you need to add/remove multiple classes based on different conditions.**&&&&&&& can Send Informations to Html by Func Like (ngclass=”Func()”)   Important Part In Comparasion**
    
    Similarly, style binding [style.property]="expression" handles single style properties, while ngStyle manages multiple style properties at once through objects.
    

---

---

- **Sending Data Between 2Component     —- 2way if C Far Apart —3ways If C (parent&child)**
the 2 way built in Observable design Pattern 
in 2 way u will subscribe on event(Custom Event Implemented by u or Builtin Event In Angular)
- building event by u need 3 Steps 
1→ Create Event(Func On Ts) where the place where u will Load Ur Data Which U will subscribe On It In Future
- 2→ Fire It In Func() When it Called The Event will Be Available to Subscribe on it
- 3→ Subscribe On It In Ts For Component Which Need To Use Date IN Ur Event 
—→ ts for  ur component named Observer

- **Builtin Event (Named Observable)
Any Observable have some built in Methods 
1→   next   :()⇒{},
2→   error :()⇒{},
3→   Complete :()⇒{},

4—>UnSubscribe :()⇒{}  ————— Calling In OnDestroy() LifeCycle For Component**

- How To Use it 
Create Shared Service 
Create New Observable (Behavioural , Subject , etc )

```
export class DataService {
  private dataSubject = new Subject<any>();
  public data$ = this.dataSubject.asObservable();

  sendData(data: any) {
    this.dataSubject.next(data);
  }
}
```

**In Sender Component** 
Hold Data And Send In Method Next For Observable  After Injection The service U Created 

```
export class SenderComponent {
  constructor(private dataService: DataService) {}

  sendData() {
    this.dataService.sendData({ message: 'Hello from sender!' });
    
    //// Comment : this Method Sending Data IN Next Method
  }
}

```

## **Receiver** Component

- Make Component Implements OnInit, OnDestroy 
Then Subscribe On Observable

```
export class ReceiverComponent implements OnInit, OnDestroy {
  receivedData: any;
  private subscription: Subscription;

  constructor(private dataService: DataService) {}

  ngOnInit() {
    this.subscription = this.dataService.data$.subscribe(data => {
      this.receivedData = data;
    });
  }

  ngOnDestroy() {
    this.subscription.unsubscribe();
  }
```

---

---

---

---

---

---

---

---

-

the third Way TO Send Date Between 2 CoMponent If there is Child And Parent

 (@Input , @OutPut)         +   (@ViewChild) 

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

---

### ***Directives***

- Components (Selector , Imports[], TemplateURL , StyleURl)  #Finished
- BuiltIn Directives (*ngFor , *ngIf , *ngSwitch)  VS  (Comparasion With @For , @If , @Switch)
- Attributes Directives (NgClass , NgStyle) VS (Comparasion With ClassBinding && StyleBinding)

**Declaration : Some Of Attributes That Used To Change In Dom Of ym My WebSite Page.**

- Summery for reason to use Directives for Iterating on Elements on DOM
    
    i can do there job with (Html , js , ts ) With out Angular 
    but Angular more Speed more Accurance 
    Explaining this part (to change dom u should in Func In file Ts put some Conditons on specific tags u need to iterate on it that  that commited u to give References In Ts And Html        and that make u less accurance in coding ) {that the problem withch Angular Solve To u by using built in Directives   }  
    

كل الي عايز اقوله لنفسي في الجزء دا كام معلومه وارد يتنسوا 
تكرار ال Directive  علي نفس ال  Tag   (***~~Deprecated~~***)
(ng-Template)    , **(ng-container)** (بيكونوا موجودين قدامك في ال ode  ولكن مش موجودين في ال  DOM) تنظيما فقط

***ng-Container*** 🈳 using when u need to Organize Code In Template(Html) Without Adding New Element In **DOM**

***ng-Template*** :- using when Create Element In HTML with Reference Name its Not Use Unless u Calling it By Reference Name  

```html
<!-- ملف alert.component.html -->
<div class="alert">
  <h3>تنبيه!</h3>
  <!-- هنا سيتم إدخال المحتوى من الخارج -->
  <ng-content></ng-content>
</div>

<!-- عند الاستخدام -->
<app-alert>
  <!-- هذا المحتوى سيظهر مكان ng-content -->
  <p>هذا تحذير مهم جداً!</p>
</app-alert>
```

***ng-Content*** 🈴 using when u need to Allocate Place In Html Still Preparing to Adding Code on it In the Future By another Component

```html
<!-- parent.component.html -->
<app-child>
  <!-- هذا المحتوى سيذهب لـ ng-content في الطفل -->
  <ng-template #customTemplate>
    هذا من الأب لكنه لن يظهر حتى يستدعيه الطفل
  </ng-template>
  
  <p>هذا سيظهر مباشرة في الطفل</p>
</app-child>

<!-- child.component.html -->
<div>
  <h4>محتوى من الأب:</h4>
  <ng-content></ng-content> <!-- سيظهر الفقرة <p> فقط -->
  
  <h4>محتوى من القالب:</h4>
  <ng-container *ngTemplateOutlet="customTemplate"></ng-container>
</div>
```

### ***Component Life Cycle***

**Ctor**  🈯 Using For 2 Job (**Initialize** Any Thing  ,  **Inject** Services),

***ngOnChange*** 🈯 Using ***2Times*** (**Creation** Component  , When Value Of @Input Change it Will calling)

***ngOnInit***          🈯 Using ***1Time*** After All Change Detected by Angular (ngOnChange if @input Founded*)*

***ngDoCheck*    🈯  Using When U Need To Check If Data Loaded IN Some where**

***ngAfterContentInit*** 🈯 Using ***1Time*** When Angular Complete The Content Projection && External Content Loaded 

***ngAfterContentChecked*** 🈯  using After ***ngAfterContentInit  if u need***

***ngAfterViewInit*** 🈯 Using ***1Time***  After Component Has **Full Initialized** And Its Childs Must Using @ViewChild

- ***ngOnDestroy***
    - This method will be invoked just before Angular destroys the component. Use this hook to unsubscribe observables and detach event handlers to avoid memory leaks.

### ***Services***

that is Func With Decorator @Injectable using for ***carring Data between*** 2Componen  *Apart* Of each Other

### ***Guard***

its Func Always has Behavior Return T/F And Put It In File Routs On Rout Which  u need to take its Owen behavior

in any Func Not Just Gaurd iF u need To Inject Service That not have Any Ctor To Inject It ON It 
u must use ***Inject***(Service Name)

### ***Routing***

**2 Big Consepts (1→Built in Directives For Routing      ,  2→ Built in Services For Routing )**

1→ {**[routerLink] , [routerlinkActive]  ,[routerlinkActiveOptions] , [ QueryParams] , [fragment]** 

### **`*[ActivatedRoute]*`**  }

have some methods {  [SnapShot]  ,  [**snapshot.params**]  ,   [**snapshot.params.get(’id’)**]   }

**Reload Problem** :- All previous Methods Can`t Be Detected Informations u cant get latest Information with out Subscribe On Result Of It

### ***Interceptor***

it use To Controle On Requests And Responds In Ur App

### ***Resolver Like Structer directive***

مهمهمهمهمهمهمهمهمهمهمهمهمهمهمهمهمهمهمهم
a **resolver** helps to fetch data before a route is activated. It allows you to resolve (fetch or prepare) data for a route before the component associated with that route is displayed. This is useful when you want to ensure that the data required for the component is available before the user navigates to that route, improving the user experience by avoiding loading states or showing incomplete information.

### ***Defer SEO***

### ***Eager Loading vs Lazy Loading***

in Angular That Meaning that any component Will Load  Once The Project **Start** 

 Component Eager Loading —→ its eager by Default

 Component Lazy Loading  —→ Use In routs (LoadComponent )

```tsx
// product-list.component.ts
@Component({
  standalone: true,
  template: `...قائمة المنتجات...`
})
export class ProductListComponent {}

// app.routes.ts
export const routes: Routes = [
  { path: '', component: HomeComponent }, // Eager
  {
    path: 'products',
    loadComponent: () => import('./product-list.component')
      .then(m => m.ProductListComponent) // Lazy
  }
];
```