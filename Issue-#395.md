

## Préparation de la suite

**khal/ui/widget.py**
La modificication  des lignes suivantes permet de modifier les couleurs

class Choice(urwid.PopUpLauncher):
234
 -        urwid.PopUpLauncher.__init__(self, self.button)
 +        urwid.PopUpLauncher.__init__(self, urwid.AttrMap(self.button, 'alert'))

class ChoiceList(urwid.WidgetWrap):
-        urwid.WidgetWrap.__init__(self, urwid.AttrMap(fill, 'popupbg'))
+        urwid.WidgetWrap.__init__(self, urwid.AttrMap(fill, 'alert'))

On dirait qu'il y a une coquille dans la désignation de la variable de couleur
"editfc" ou "edit focused" ? ne serait-il pas pertinent de n'en utiliser qu'une ?
395
-        self._original_widget = urwid.AttrMap(EditWidget(*args, **kwargs), 'edit', 'editf')
+        self._original_widget = urwid.AttrMap(EditWidget(*args, **kwargs), 'edit', 'edit focused')




La modification des lignes suivantes ne semble pas avoir d'impact
(modification du parametre de couleur ou introduction de set_attr_map()

**khal/ui/widgets.py**
class ValidatedEdit(urwid.WidgetWrap):
413            self._original_widget.set_attr_map({None: 'alert'})  # undefined use
414            self._original_widget.set_focus_map({None: 'alert'}) # undefined use 

 class DurationWidget(urwid.WidgetWrap):
495         urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns, 'theme color'))

class AlarmsEditor(urwid.WidgetWrap):
529            urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns, 'theme color'))

class AlarmsEditor(urwid.WidgetWrap):
547        urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.pile, 'theme color'))

class FocusLineBoxWidth(urwid.WidgetDecoration, urwid.WidgetWrap):
608        urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert- for what ?-'))
609        urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'for what ?'))

614            self._all.contents[0] = (self._topline_focus, ('pack- for what ?-', None))
615            inner.contents[0] = (self._vline_focus, ('given- for what ?-', 1, False))
616            inner.contents[2] = (self._vline_focus, ('given- for what ?-', 1, False))
617            self._all.contents[2] = (self._bottomline_focus, ('pack- for what ?-', None))

class FocusLineBoxColor(urwid.WidgetDecoration, urwid.WidgetWrap):




class FocusLineBoxColor(urwid.WidgetDecoration, urwid.WidgetWrap):
636
643

654 - 655
-        urwid.WidgetWrap.__init__(self, self._all)
-        urwid.WidgetDecoration.__init__(self, widget)
+        urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'alert'))
+        urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert'))


659            self._middle.contents[0][0].set_attr_map({None: 'frame focus color'})
660            self._all.contents[0][0].set_attr_map({None: 'frame focus color'})
661            self._all.contents[2][0].set_attr_map({None: 'frame focus color'})

663            self._middle.contents[0][0].set_attr_map({None: 'frame'})
664             self._all.contents[0][0].set_attr_map({None: 'frame'})
665             self._all.contents[2][0].set_attr_map({None: 'frame'})

class FocusLineBoxTop(urwid.WidgetDecoration, urwid.WidgetWrap):
673        urwid.WidgetWrap.__init__(self, self._all)
           urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'alert'))
673        urwid.WidgetDecoration.__init__(self, widget)
           urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert'))







