# Internationalization with Django

## In Views, Models, Forms and Settings use:

from django.utils.translation import gettext_lazy as _

class Order(models.Model):
	first_name = models.CharField(**_('first name')**, max_length=50)
	

## Translating templates

Use  {% trans %} and {% blocktrans %} and add {% load i18n %} at the top of your template

**{% trans** "Text to be translated" %}

The {% blocktrans %} template tag

**{% blocktrans** with name=user.name|capfirst %}
 Hello {{ name }}!
**{% endblocktrans %}**

to be continue...