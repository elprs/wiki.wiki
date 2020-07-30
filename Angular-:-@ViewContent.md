child.ts

```
import { Component, OnInit, Input, SimpleChanges, OnChanges, DoCheck, AfterContentInit, AfterContentChecked, AfterViewInit, AfterViewChecked, OnDestroy, ViewChild, ElementRef, ContentChild } from '@angular/core';
...
@ContentChild('paragraph', {static: true}) paragraph : ElementRef;

...


  }
  ngOnInit(): void {
    console.log('ngOnInit called');
    console.log('textContent ' + this.header.nativeElement.textContent);
  ====>  console.log('paragraph content ' + this.paragraph.nativeElement.textContent);

  }
...

  }

  ngAfterContentInit(){
    console.log('ngafterContent called');
 =====>   console.log('paragraph content ' + this.paragraph.nativeElement.textContent);

  }

  ngAfterContentChecked(): void {
    console.log('ngAfterContentChecked called');
  }


  ngAfterViewInit(): void {
    console.log('ngAfterViewInit called');
    console.log('textContent ' + this.header.nativeElement.textContent);


  }
  ngAfterViewChecked(): void {
    console.log('ngAfterViewChecked called');

  }

  ngOnDestroy(): void {
    console.log('ngOnDestroy called');

  }

}



```

parent.html

```
 <p #paragraph>
          //code
</p>

```