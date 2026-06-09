# projectidea - workflow - pipeline

---



```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
   
	A[TkCanvas] --> B(Get Foldar) --> C(Construct Rectangle) --> D(Move Rectangle)
	D --> E{More}
	E --> B
	E --> F(Make Bashscript)
```

