```
from django import forms

from wagtail.core import blocks
from wagtailstreamforms.fields import BaseField, register

@register('user')
class UserChoiceField(BaseField):
    field_class = forms.ModelChoiceField
    icon = 'user'
    label = 'User dropdown field'

    @staticmethod
    def get_queryset():
        return User.objects.all()

    def get_options(self, block_value):
        options = super().get_options(block_value)
        options.update({'queryset': self.get_queryset()})
        return options

    def get_form_block(self):
        return blocks.StructBlock([
            ('label', blocks.CharBlock()),
            ('help_text', blocks.CharBlock(required=False)),
            ('required', blocks.BooleanBlock(required=False)),
        ], icon=self.icon, label=self.label)
```