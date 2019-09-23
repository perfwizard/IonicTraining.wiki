# **Ionic Development**
### 1.สร้าง app ใหม่ด้วย Ionic CLI สร้าง sales app ซึ่งเป็น tab application ด้วยคำสั่ง
`ionic start Sales tabs`

เข้าไปที่ folder ของ app
`cd Sales`

### 2.สร้างหน้า page ที่ต้องการ เราจะสร้าง dashboard, quotations, invoices, customers 
* `ionic g p dashboard`
* `ionic g p quotations`
* `ionic g p invoices`
* `ionic g p customers`

pages จะถูกสร้างใน src/app/pages/ โดยอัตโนมัติ

### 3.Routing & Navigation
Routing เป็นการเซ็ท url ของแต่ละหน้าที่เราจะแสดงเมื่อมีการกด link กดปุ่ม หรือเมื่อทำ process บางงอย่างเสร็จสิ้น
```
const routes: Routes = [
  {
    path: '', redirectTo: 'login', pathMatch: 'full'
  },
  {
    path: 'login', loadChildren: './login/login.module#LoginPageModule'
  },
  {
    path: 'app',
    loadChildren: './tabs/tabs.module#TabsPageModule'
  }
];
```
เมื่อเราสร้าง app ครั้งแรกตัว Routing จะอยู่ใน app-routing.module.ts 
#### Lazy Loading
Lazy Loading เป็นการเซ็ท Routing ให้โหลด page หรือ component ที่ต้องการเมื่อจำเป็น เช่น เมื่อมีการกด menu ของ page นั้น
หากเราไม่เซ็ท lazy loading ทุกๆ page (หรือ component ในกรณีของ Angular) จะถูกโหลดมาตั้งแต่การ load app ครั้งแรกซึ่งจะทำให้ใช้เวลานานในการโหลด
ครั้งแรก การเซ็ท lazy loading เราใช้คีย์เวิร์ด loadChildren และระบุ module ของ page นั้นๆที่จะโหลด เช่น 
> {
    path: 'login', loadChildren: './login/login.module#LoginPageModule'
  },

จะบอก Routing ว่าให้โหลด LoaginPageModule ในไฟล์ ./login/login.module เมื่อมีการเรียก url ที่ตรงกับ 'login'
การทำงานต่อจากนั้นเมื่อ Ionic load module ที่ระบุไว้มาแล้วพบว่ามีการกำหนด routing ใน module ที่โหลดมาก็จะไปทำการ match
pattern ของ url เพื่อโหลด page ที่ระบุไว้ เช่น ใน app ของเรามี tabs.router.module.ts ที่ระบุ routing ของ child pages

```
const routes: Routes = [
  {
    path: '',
    component: TabsPage,
    children: [
      {
        path: 'dashboard',
        children: [
          {
            path: '',
            canActivate: [AuthGuard],
            data: {
              roles: 'ADMIN'
            },
            loadChildren: () =>
              import('../dashboard/dashboard.module').then(m => m.DashboardPageModule)
          }
        ]
      },
      {
        path: 'user',
        children: [
          {
            path: 'dashboard',
            canActivate: [AuthGuard],
            data: {
              roles: 'USER'
            },
            loadChildren: () =>
              import('../user-dashboard/user-dashboard.module').then(m => m.UserDashboardPageModule)
          }
        ]
      },
      {
        path: 'quotations',
        children: [
          {
            path: '',
            canActivate: [AuthGuard],
            loadChildren: () =>
              import('../quotations/quotations.module').then(m => m.QuotationsPageModule)
          }
        ]
      },
      {
        path: 'invoices',
        children: [
          {
            path: '',
            canActivate: [AuthGuard],
            loadChildren: () =>
              import('../invoices/invoices.module').then(m => m.InvoicesPageModule)
          }
        ]
      },
      {
        path: 'customers',
        children: [
          {
            path: '',
            canActivate: [AuthGuard],
            loadChildren: () =>
              import('../customers/customers.module').then(m => m.CustomersPageModule)
          }
        ]
      }
    ]
  }
];
```


### 4.Reactive Forms & Validations
Ionic มี forms 2 รูปแบบ คือ Template Forms และ Reactive Forms เราจะใช้ Reactive Forms เป็นหลักเพราะทำให้ HTML ดูเป็นระเบียบกว่าและสามารถเขียน automate test ได้โดยไม่ต้องรอ UI design
``` 
this.quotationForm = this.fb.group({
      quotationNo: ['', Validators.required],
      quotationDate: ['', Validators.required],
      customer: ['0', Validators.required],
      expireDate: ['', Validators.required],
      paymentTerm: '0',
      referenceNo: '',
      pic: '',
      subtotal: [0, Validators.required],
      otherCharges: [0, Validators.required],
      vat: [0, Validators.required],
      grandTotal: [0, Validators.required],
      quotationItems: this.fb.array([this.createQuotationItems()])

    });
```


### Routing Guards

### Observable & Promise

### Web API & Http

### Real World Scenario

