

## Préparation de la suite

khal/ui/widget.py
class ValidatedEdit(urwid.WidgetWrap):
413            self._original_widget.set_attr_map({None: 'alert'})  # undefined use
414            self._original_widget.set_focus_map({None: 'alert'}) # undefined use 

 class DurationWidget(urwid.WidgetWrap):
495         urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns, 'theme color'))

class AlarmsEditor(urwid.WidgetWrap):
529            urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns, 'theme color'))

class AlarmsEditor(urwid.WidgetWrap):
547        urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.pile, 'theme color'))





