## Seperation of UI from MetaUI rule engine

This document discuss possible ways how we could separate rule engine from its UI layer so it could be
UI widget library agnostic to allow you plug-in any angular based framework but first most of these 
notes to be prototyped first to see if there is a way. 



### Current State

MetaUI was build around `PrimeNG` but there was always a goal to be independent from any UI based framework so  it was split into 2 main parts:

* **core**
* **layouts**

![Schema](https://raw.githubusercontent.com/ngx-meta/rules/master/docs/meta/meta-wiki-1.png)

##### Core 

Core is relatively independent and in this layer we reference UI components  only inside OSS 
definition files by their name. Just like you can see in the picture above. 

Here we say only e.g.: If it is type `Money`, instantiate component that is called `CurrencyComponent`

```ts
 type="Money" {
        component: CurrencyComponent;
        bindings:{
            money:$value;
            currencies:${properties.get("currencies")};
        }
    }
```

However if you know `Angular` enough you know can't really instantiate a component based on its name 
you need to have a **type**. For these reason we have `Component Registry` that maps a name to a type.

##### Layouts

Widgets can be pretty easily defined but what about Layouts? `Layouts` are basically containers 
that are created in order to create a placeholder for some widgets or other layouts. 

Let me give you example with this container `MetaFormTable` used to render a form fields. It needs 
to be backed up by some real visual component that knows how to do that.

```ts
<ng-template [ngIf]="isFiveZoneLayout">

  <aw-form-table #metaFormTable [editable]="editing" [useFiveZone]="isFiveZoneLayout"
                 [omitPadding]="isNestedContext()"
                 [editabilityCheck]="false"
                 [labelsOnTop]="showLabelsAboveControls">


    <aw-top *ngIf="canShowZone('zTop')">
      <ng-template ngFor let-curentField [ngForOf]="zTop()">
        <m-context [field]="curentField">
          <m-form-row [field]="curentField" [editable]="editing"
                      [initialSize]="'x-large'"></m-form-row>
        </m-context>
      </ng-template>
    </aw-top>
      ...
```

As you can see we use directly `<aw-form-table>` component that does the jobs but it requires direct
reference, which means import of actual component. This is something we try to avoid and leave the 
rendering to the UI Library!

In this other example we have another container that can render list of collapsible sections so you can place 
your dynamic content into it. 

```ts
  <m-context *ngFor="let layout of allLayouts; let i = index" [layout]="layout.name"
             [operation]="sectionOperations[layout.name]"
             (afterContextSet)="afterContextSet($event)"
             (beforeContextSet)="beforeContextSet($event)">

        <aw-section [title]="sectionProp('title', layout.name, null)"
               ...>

            <m-include-component></m-include-component>
        </aw-section>
  </m-context>
``` 
Its always the same, we use `<m-context>` that pushes set of context keys along with values which 
triggers other rule evaluation to give us final set of properties that we use to initialize these 
components in the template with proper inputs. 

For all this the `MetaUI` has a direct dependency!


### Future state

Let's start from application level from the way how it could be used:

```ts
@NgModule({    
    imports: [
        ...        
        MetaUIRulesModule.forRoot(),
        MaterialRulesModule.forRoot(),       
        //PrimeNGRulesModule.forRoot(),       
    ]    
    bootstrap: [AppComponent]
})
export class AppModule {	
}
```

On the root level you import main `MetaUIRulesModule` module that registers all the necessary services such as
`ComponentRegistry`, it also load system rules where it has no reference to any components, 
and then you could plug-in your own UI implementation  `MaterialRulesModule.forRoot()` that :
* Registers layout implementations
* Registers available components with a `ComponentRegistry` root service
    * We don't really need to register all at once. Component types are read from registry once they are used. 
* In case of i18n, it could register dynamic translations



And `MetaUIRulesModule` would know nothing about underlying UI library. 

Of course there would be other challenges and refactoring such as:
  * We need to refactor the key component  `MetaIncludeComponent` to have less dependency on the current `rules/lib/core
  * Need to migrate the whole concept of BaseComponent that aggregates common functionality
    * Revisit this as we to leave actual implementation on the UI library we might not even need this.
  * Revisit external libraries that are currently used by MetaUI for collections manipulation  
    * We should see if we can not replace it with native ones. 
  * We still need some notion of `AppConfig` and `Environment` that currently exists in the library to be able to pass and share 
  things around.
  

The flow might work like this:

1. Once we import `MetaUIRulesModule.forRoot()` it will:
    * Use `APP_INITIALIZER` to preload system rules as they must be loaded first
    * Providers are registered  at the root level
        * Here I am thinking to keep `AppConfig`, `Environment` but I think it should be renamed to 
            `RulesConfig` as we dont want to really configure application anymore only the MetaUI
            subsystem
    * We don't need it now but to be able to use routing we need to expose some kind of API to MetaUI.
    I don't think we should import whole router
    * It will register default routing that we have in the core like transition to detail page or ErrorComponent 
    if we are not able to instantiate a component    

2. Import specific UI library implementation that will:
    * Use `APP_INITIALIZER` to load library specific rules
        * Each library defines its own set of rules that refers to existing components/widgets
    * Registers Component types with a component Registry          
    * Registers Layout implementations with `ComponentRegistry` and create OSS definition
    * UI Library registers necessary styles with the angular.json
        * Currently we have a schematics for that
        * We need to maintain different libraries and extend our schematics with option what UI library 
        need to be preconfigured. 
        * We will still keep this as a monorepo, but anybody is able to extend this on his/her own.
                                        




I think we have covered this enough from usage or more from developer perspective but now let's move one level down and 
look at at actual implementation. 


### Separate Libraries

Let's create a library  for existing `PrimeNG` with module `PrimeNGRulesModule` and move all the 
`libs/lib/components` code to this new module.



 `MetaUIRulesModule` we need refactor 2 key parts:
 
 * `MetaIncludeComponent` which extends from generic IncludeComponent. I will still keep both but need to do
 a few adjustments

* `uimeta.ts` to expose better way to load rules so application just passes its TS object, provide rule ranking 
and this can be used from a core metaui, ui library or from the application if needed. 

 
**Build-in OSS rules  ( core )**

There are rules as already mentioned above that pre-set implicit values and they don't refer  to any 
visuals. 

e.g.:

```ts
object { class: ${ Meta.className(object)} }
object declare { class: ${ Meta.className(object) } }

operation=search {
    class:${values.get("class")}
}

operation=(edit, create, search) {
    layout { editing:true; }
    class { editing:true; }
    field { editing:true; }
    action { editing:true; }
}
operation=(view, list) {
    layout { editing:false; }
    class { editing:false; }
    field { editing:false; }
    action { editing:false; }
}

field {
    visible:$${!properties.get("hidden")};
    editing=true  { editable:true; }
    editing=false { editable:false; }
}

class {
    @trait=fiveZones {
        zones: zLeft, zMiddle, zRight, zTop, zBottom, zDetail;
        fiveZoneLayout:true;
    }
    @trait=oneZone {
        zones: [zLeft, zDetail];
    }
    @trait=tableZones {
        zones: [zMain, zLeft, zRight, zTop, zBottom, zDetail];
    }

    operation=(create,edit,view,search) {
        trait: fiveZones;
    }
    operation=(list) {
        trait: tableZones;
    }
}
```



##### Layouts (core) 

Layouts is where will be most of the work and some challenges. Here we want to keep existing 
logic that is in current metaui components but leave most of the  template implementation to the UI library. 

To separate this I am thinking  that MetUI will still keep Layout part but on the places where 
we refer to some external component we will use some kind of _Rendering Template._ Not sure if this is fully 
possible the way we instantiate this but.. 

e.g. 

*  There is a `MetaLayout` class that should be abstract  that provides common set of method 
to work with the layout properties pushed to current context. 


```ts
export class MetaLayout extends MetaBaseComponent implements OnDestroy {
  /**
   * List all available Layouts defines for current Context
   */
  protected _allLayouts: ItemProperties[];

  /**
   * Layout sorted by zones. Each implementation can support different zones.
   */
  protected _layoutsByZones: Map<string, any>;

 ...

  /**
   * Retrieves all available and active layouts for zones defined by subclasses
   *
   */
  get allLayouts(): ItemProperties[] {
    ...
  }

  /**
   * Retrieves all available and active layouts and aggregate them their name
   *
   */
  get layoutsByZones(): Map<string, any> {
    ..
  }
```

and every MetaUI `layout` container inherits from this class to implement some functionality except Forms.


e.g.: 
**MetaSections**

```ts
@Component({
  templateUrl: 'meta-sections.component.html',
  styleUrls: ['meta-sections.component.scss']
})
export class MetaSectionsComponent extends MetaLayout implements AfterViewInit {
  ..
  sections: SectionComponent[];


  ngOnInit(): void {
    super.ngOnInit();

    this.allLayouts.forEach((value: ItemProperties) => {
      this.sectionOperations[value.name] = 'view';
    });
  }

  /**
   * Action handler to broadcast event outside so it can be handled by the application
   *
   */
  onAction(name: string, sectionIndex: number, cnxName: string, event: any): void {
        
..
  }

  /**
   *
   * Retrieves a property from the current context
   *
   */
  sectionProp(propName: string, cnxName: string, defaultVal: any): any {
        ...
  }
```

with following HTML template creating dependency to `aw-section`:

```html
 <m-context *ngFor="let layout of allLayouts; let i = index" [layout]="layout.name"
             [operation]="sectionOperations[layout.name]"
             (afterContextSet)="afterContextSet($event)"
             (beforeContextSet)="beforeContextSet($event)">

    <aw-section [title]="sectionProp('title', layout.name, null)"
               ...>

      <m-include-component></m-include-component>
    </aw-section>

  </m-context>
```

Here we could end up with something like this:

```ts
export class MetaSectionsComponent extends MetaLayout implements AfterViewInit {
   /**
     * Main rendering template provided by UI library  
     */
    @ViewChild('renderingTemplate')
    rendererTemplate: TemplateRef<any>;

```  

and HTML:
```html
<m-context ..>

   <ng-container *ngTemplateOutlet="rendererTemplate;context:{binding1, 2,..}">
        
   </ng-container> 
  </m-context>
```

This way we will keep the context management and iteration in the main template and leave the 
rest to the UI library to attach a component for each usecase.  Not all the component will be possible 
to extend like this.

MetaUI containers both `layouts` and `forms` works with pre-defined zones. We will not change this now as later in this 
document I describe some way we can get around this. 

Forms as the `container` to host actual input widgets it needs to be reimplemented  for each
ui library as there is specific css layout system, specific ui components, etc..

When you look at the `primeNG` or `Material 2`, all provides you with components to add widgets for input, 
hint and handle error but for a developer its allot of repetition. 

You want maximum productivity to keep the heavy lifting to the component and let developer to focus only 
on the assembly.    

Looking at this [demo][1] and the way you define forms mostly likely you will not make it any better you need all this, but 
you can simplify it for the developer who uses it.  

So instead of having something like in above demo, you want something like this:

```html
<!-- you could pas labels on top , embeded within the field and so on  -->
<FormContainer [labelsMode]="'inline'">
    
    <form-row label="First Name" hint="This is your first name">
        <input matInput [(ngModel)]="object.firstName" required>
    </form-row>
    
    <form-row label="Last Name" hint="This is your last name">
        <input matInput [(ngModel)]="object.lastName" required>
    </form-row>
</FormContainer>

```

This can render nice form without worrying about its internals how to structure the layout, positioning etc.. 

You want to just assemble things together. And having things wrapped in this container or form-rows
you can easily add additional feature to it on one single place. When you decide you want to put 
things into 2 columns it should be easy instead of learning how to do it in flex layout and adjusting
css properties.

```html
<!-- you could pas labels on top , embeded within the field and so on  -->
<FormContainer [labelsMode]="'inline'">
    <left-colum>  
        <form-row label="First Name" hint="This is your first name">
            <input matInput [(ngModel)]="object.firstName" required>
        </form-row>
        
        <form-row label="Last Name" hint="This is your last name">
            <input matInput [(ngModel)]="object.lastName" required>
        </form-row>
    </left-colum>
    <right-colum>  
            <form-row label="Date of birth" hint="This is your first name">
                <mat-datepicker #myDatepicker></mat-datepicke>
            </form-row>            
   </right-colum>
</FormContainer>
```


There is big difference if we are making things for better re-usability so developer spend 2 mins to 
assemble form instead of 1 days dealing with layouts, styling and so on.  

But either way `MetaUI` core subsystem will have only a rule engine and minimum set common UI logic that does not 
have any dependencies. And UI library extending it will be responsible to provide all the visuals.


We could end up with something like this:

![Schema](https://raw.githubusercontent.com/ngx-meta/rules/master/docs/meta/meta-wiki-2.png)


###### PrimeNgRulesModule

Now we are on the UI library level, which needs to:

* Register component with `ComponentRegistry`
* Configure UI specific OSS rules
* Implement Layouts

This will more experimental to see and test different ways here. 


**OSS**


On this level you need to define UI library specific rules both for fields and layouts so they 
referer to real components.

```ts
field {
    type         { component:StringComponent; bindings:{value:$value} }
    type=(boolean, Boolean) {
        editable {
            component:CheckboxComponent;
            bindings:{ type:"form"};
        }
    }
    type=(Number) {
        bindings:{formatter:$formatters.integer; };
        editable { component:InputFieldComponent;  }
        operation=search { bindings:{formatter:$formatters.blankNull.integer} }
    }

    type=Date   {
        component:DateAndTimeComponent;
        bindings:{ showTime:false; formatter:shortDate};

        fiveZoneLayout = true {}

         @trait=dateTime editable {
            bindings:{formatter:dateTime; showTime:true};
         }

    }
    
    
layouts {
        ...        
    @trait=Tabs { visible:true; component:MetaTabs }
    @trait=Sections { visible:true; component:MetaSectionsComponent }
    @trait=Form { visible:true; component:MetaFormComponent }
    @trait=Stack { visible:true; component:MetaElementListComponent }
    ..
}    
```

You can see here actual components names and for these we need to register name to types so they 
can be instantiated as already mentioned above.



**Layouts**
* Form container or how we call it in the current implementation `FormTable` is something we will need
to implement here on this level.
* Some layouts needs to be reimplemented completely for some we should be just fine dto define _rendering 
templates_ (but this must be tested. Maybe we will move everything to this layer)
* Anything visual goes here!



There is not much to add to this section is this is more about to prototype something and go from there. 



**Declarative Layout**

Even current `metaui` relies on some predefined zones with a naming conversion `zLeft, zRight, ZTop,`
etc.. but it does not have to be like this if we have way how to define flexible layout with named zones. 
It does not matter if you deal with some `css grid system`, or you use `FlexLayout` you always need to deal
with pretty low level thing (css, grid systems, positioning elements on the page uff. ).

We just want to have a component that could look like this where you are able to declare layout and dont 
mess with HTML elements and CSS. This is on our todo list.


 e.g. :

```html
<aw-flex-layout pattern="(hbox (vzone MYLEFT) (vzone MYRIGHT))" >
        <aw-flex-content zone="MYLEFT">
                some fields
        </aw-flex-content>
              
         <aw-flex-content zone="MYRIGHT">
                some fields        
         </aw-flex-content>

</aw-flex-layout>

```

It would render one horizontal box with **two named** columns _left_ and _right_ for 
holding a content. `aw-flex-content` would just place your content into specific `zone`. With this 
you can define any kinds of layouts on the page. Basically the layout pattern would be parsed into a
tree and then we would traverse a tree and render each box and zone. We don't want developers to 
trouble with detail of any css layout system.




 

[1]: https://github.com/angular/material2/blob/master/src/demo-app/input/input-demo.html  
 
 

 

 


    
 
    

 
 



