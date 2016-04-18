This guide on how to use ListViewSubItemEdit is for Masm32

Add a data variable to your `.data` section of the `LVSUBITEMEDIT` structure type. This is used to prepare all the necessary properties required for the sub item editing control. The `LVSUBITEMEDIT` structure is included in the `ListViewSubItemEdit.inc` file.
```
.data
lvsie                   LVSUBITEMEDIT <>
```
Add additional variables for other things like listview handle, iItem and iSubItem in your `.data?` section.
```
.data?
hListview               DD ? ; handle to listview control
iItem                   DD ? ; row in listview
iSubItem                DD ? ; subitem in listview
```
Make sure you obtain the revelant handles to your listview somewhere in your code (ideally `WM_INITDIALOG`):
```
Invoke GetDlgItem, hWin, IDC_LISTVIEW
mov hListview, eax
```
Handle the `WM_NOTIFY` message event for your listview to add the sub item edit control when user clicks on an item/subitem:
```
.ELSEIF eax == WM_NOTIFY
    mov ecx, lParam
    mov ebx, [ecx].NMHDR.hwndFrom
    mov eax, [ecx].NMHDR.code
    .IF ebx == hListview
        .IF eax == NM_CLICK
            ; this is where we will add in our code to enable subitem editing
        .ENDIF
    .ENDIF
```
Add in the function call to `ListViewGetItemClicked` which fetches our iItem and iSubItem that has been clicked:
```
.ELSEIF eax == WM_NOTIFY
    mov ecx, lParam
    mov ebx, [ecx].NMHDR.hwndFrom
    mov eax, [ecx].NMHDR.code
    .IF ebx == hListview
        .IF eax == NM_CLICK
            Invoke ListViewGetItemClicked, hListview, lParam, Addr iItem, Addr iSubItem
            .IF eax == TRUE ; an item/subitem was clicked and we have the info now in iItem and iSubItem
                ; Prepare lvsie (LVSUBITEMEDIT) before our call to ListViewSubItemEdit
            .ENDIF
        .ENDIF
    .ENDIF
```
Pass in the relevant information to the lvsie variable and call `ListViewSubItemEdit`:
```
.ELSEIF eax == WM_NOTIFY
    mov ecx, lParam
    mov ebx, [ecx].NMHDR.hwndFrom
    mov eax, [ecx].NMHDR.code
    .IF ebx == hListview
        .IF eax == NM_CLICK
            Invoke ListViewGetItemClicked, hListview, lParam, Addr iItem, Addr iSubItem
            .IF eax == TRUE ; an item/subitem was clicked and we have the info now in iItem and iSubItem
                lea ebx, lvsie
                mov eax, iItem
                mov [ebx].LVSUBITEMEDIT.iItem, eax
                mov eax, iSubItem
                mov [ebx].LVSUBITEMEDIT.iSubItem, eax
                mov eax, hListview
                mov [ebx].LVSUBITEMEDIT.hListview, eax
                mov eax, hWin
                mov [ebx].LVSUBITEMEDIT.hParent, eax
                mov eax, LVSIC_EDIT ; type of control used, currently edit is only supported
                mov [ebx].LVSUBITEMEDIT.dwControlType, eax
                lea eax, TestEditInitProc
                mov [ebx].LVSUBITEMEDIT.lpControlInitProc, eax
                lea eax, TestEditProc
                mov [ebx].LVSUBITEMEDIT.lpControlProc, eax
                lea eax, TestEditValidProc
                mov [ebx].LVSUBITEMEDIT.lpControlValidProc, eax
                mov eax, TRUE
                mov [ebx].LVSUBITEMEDIT.dwAllowWraparound, eax
                Invoke ListViewSubItemEdit, Addr lvsie ; creates our sub item edit control
            .ENDIF
        .ENDIF
    .ENDIF
```
This is just an example, you may have to modify some things in your own projects to achieve the same results. For a more in depth look at how to add the ListViewSubItemEdit to your own listview, please view the example RadAsm project LVSIETest.
