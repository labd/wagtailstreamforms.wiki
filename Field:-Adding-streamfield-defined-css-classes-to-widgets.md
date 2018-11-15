This is a bit hacky, currently without changing the core widgets can be defined within the options and passed into the field like below. This will enable a css class to be set from the streamfield's block.

As long as SingleLineField.widget is not set to anything it won't get overwritten in https://github.com/AccentDesign/wagtailstreamforms/blob/3-dev/wagtailstreamforms/fields.py#L70

```
from django import forms
from wagtail.core import blocks
from wagtailstreamforms.fields import BaseField, register


@register('singleline')
class SingleLineField(BaseField):
    field_class = forms.CharField
    label = 'Text field (single line)'

    def get_options(self, block_value):
        options = super().get_options(block_value)
        widget = forms.widgets.TextInput(
            attrs={'class': block_value.get('css_class')}
        )
        options.update({'widget': widget})
        return options

    def get_form_block(self):
        return blocks.StructBlock([
            ('label', blocks.CharBlock()),
            ('help_text', blocks.CharBlock(required=False)),
            ('required', blocks.BooleanBlock(required=False)),
            ('css_class', blocks.CharBlock(required=False)),
            ('default_value', blocks.CharBlock(required=False)),
        ], icon=self.icon, label=self.label)
```
