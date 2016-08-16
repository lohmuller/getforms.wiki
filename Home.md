```javascript

function getforms(form, noroot){
	if(form == null) 
		form = "form";
	
	function getInputs(form){
		var data = [];
		$(form).find("input:not([type='radio']), select, input:checked").each(function(key, element){
			
			var value = $(element).val();
			var name = $(element).attr('name');
			data.push({'value' : value, 'name' : name})
		});
		data = $.extend({}, data);
		return data;
	}
	
	var dados
	if(noroot == false){
		dados = getInputs(form);
	} else {
		dados = {};
		$(form).each(function(key, forms){
			var formId = $(forms).attr("id");
			dados[formId] = getInputs(forms);
		});	
	}
	return dados;
}


```