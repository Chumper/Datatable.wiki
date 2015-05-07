_This is based on an answer given to a question in the bug tracker (https://github.com/Chumper/Datatable/issues/312)_

This is how I do it:

![screen shot 2015-05-07 at 10 21 59 am](https://cloud.githubusercontent.com/assets/1050232/7506414/00ab5364-f4a3-11e4-89eb-3519e302ce65.png)

This is a jQuery Datepicker (although, you could use anything!).

I change the [Datatable template](https://github.com/Chumper/Datatable/blob/master/src/views/javascript.blade.php) (_although you can now use setOptions, and that would be the preferred way_) so that this is added to the Javascript output:

    "fnServerParams": function ( aoData ) {
        aoData.push(
            { "name": "date", "value": $('input[name="date"]').val() }
        );
    },

Then, on the controller that creates my Datatable query, I simply check if the `date` value has been set, and if it has, I will modify the query before passing it to `Datatable::query`

        $query = DB::table('articles')
            ->where('company_id', $company_id);

        if (Input::has('date')) {
            $query = $query->where('date', '=', $query);
        }

        return Datatable::query($query)
            ->showColumns($columns)
            ->searchColumns($columns)
            ->orderColumns($columns)
            ->make();

Finally, adding to the javascript template the code to detect changes on the input field to refresh the datatable when the field is updated will bring it all together.

        // ....
        oTable = jQuery('#{{ $id }}').dataTable({
        // ...
        })
        $('input[name="date"]').change(function() { oTable.fnDraw(); });
