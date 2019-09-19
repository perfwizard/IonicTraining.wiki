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

### 3. Routing & Navigation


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

