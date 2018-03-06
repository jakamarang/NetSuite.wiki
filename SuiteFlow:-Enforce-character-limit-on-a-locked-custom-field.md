A locked custom field happens when the bundle object(in this case the custom field) was marked as LOCK ON INSTALL = T upon bundle build. When the business requires access to this field, users just can't as they wont be able to edit the properties of the field. Cases where administrator needs to apply a character limit to this field can become challenging to implement.

Below is a workflow solution that aims to address this requirement without the need to rebuild and push the original bundle.

> Note: Assuming 10 is the desired character limit.<br /> 
> Field Id: 'custitem_field'<br /> 
> Field Label: CustItem Field

1. Login as Administrator and navigate to _Customization_ > _Workflow_ > _Workflows_ > _New_
2. Set:<br /> 
	Name			: Limit CustItem Field Character<br /> 
	Record Type		: Item<br /> 
	Sub Types		: Inventory Part (select all types that applies)<br /> 
	Execute as Admin	: TRUE<br /> 
	Released Status		: Released<br /> 
	Initiation		: Event Based = T<br /> 
	Event Definition	: On Create = T | On View or Update = T<br /> 
3. Save
4. Click on State 1 and on State panel(right), click New Action
5. Select **Show Message** and set:<br /> 
	Trigger On		: After Field Edit<br /> 
	Triggering Client Fields: Description Single Feed<br /> 
	Condition		: Custom Formula = T | Formula = `nlapiGetFieldValue('custitem_field').length > 10`<br /> 
	Text			: Only 10 characters are allowed!<br /> 
6. Save
7. Click on New Action again and choose **Confirm** then set:<br /> 
	Trigger On		: Before User Submit<br /> 
	Condition		: Custom Formula = T | Formula = `nlapiGetFieldValue('custitem_field').length > 10`<br /> 
	Text			: The character limit for CustItem Field has reached the maximum of 10. Limit the character or otherwise it will be truncated.<br /> 
8. Save
9. Click on New Action again and choose **Set Field Value** then set:<br /> 
	Trigger On		: Before User Submit<br /> 
	Condition		: Custom Formula = T | Formula = `nlapiGetFieldValue('custitem_field').length > 10`<br /> 
	Field			: CustItem Field<br /> 
	Value			: Formula = T | `nlapiGetFieldValue('custitem_field').substring(0,10)`<br /> 
10. Save and click Done Editing

