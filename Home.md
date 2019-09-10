```
npm install jquery --save
```

```
"scripts":  ["./node_modules/jquery/dist/jquery.min.js"]
```

```
import { Component, OnInit } from '@angular/core';
import * as $ from 'jquery';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent implements OnInit{
  title = 'resolver-param';

  ngOnInit() {
    $(document).ready(function(){
      console.log('page title', this.title)
    })
   
  }
}

```