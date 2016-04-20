The `lpControlInitProc` is a field defined in the `LVSUBITEMEDIT` structure. It is a pointer to a user defined function that is called when the sub item edit control is created. This optional function allows the user to carry out any initialization required before the control is shown. If you dont require to use this feature, then the `lpControlInitProc` member of `LVSUBITEMEDIT` can be set to `NULL`.

`lpControlInitProc` has 5 parameters: `hListview:DWORD, hControl:DWORD, dwItem:DWORD, dwSubItem:DWORD, lParam:DWORD` that are passed to it for your convenience. Some of the parameters may not be required. 

You should define your `lpControlInitProc` in your project as (in our example it is called TestInitProc):

`TestInitProc PROTO :DWORD, :DWORD, :DWORD, :DWORD, :DWORD`

and the function as:
```
TestEditInitProc PROC hListview:DWORD, hControl:DWORD, dwItem:DWORD, dwSubItem:DWORD, lParam:DWORD
    ; place your initialization code here
    mov eax, TRUE ; return true to continue
    ret
TestEditInitProc ENDP
```
Returning `TRUE` from your `lpControlInitProc` will continue execution of the sub item edit control. Returning `FALSE` will stop the execution of the control and it will not be created or shown to the user.

Somewhere in your code, you can set the `lpControlInitProc` member of `LVSUBITEMEDIT` like so:

```
.data
lvsie                   LVSUBITEMEDIT <>

.code
  .
  .
  .
lea ebx, lvsie ; lvsie is the variable set in our .data section
lea eax, TestInitProc ; load the offset of TestInitProc to eax
mov [ebx].LVSUBITEMEDIT.lpControlInitProc, eax ; sets the field to the value required.
  .
  .
  .
```