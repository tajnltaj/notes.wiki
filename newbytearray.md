<!DOCTYPE html>
<html>

<head>
    <title>KLM</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="shortcut icon" type="image/png" href="favicon.ico" />
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/js/bootstrap.min.js"></script>
    <script type="text/javascript"
        src="https://cdnjs.cloudflare.com/ajax/libs/bootstrap-datepicker/1.4.1/js/bootstrap-datepicker.min.js"></script>
    <link rel="stylesheet"
        href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap-datepicker/1.4.1/css/bootstrap-datepicker3.css" />
    <style>
        label,
        h2 {
            color: #00a1de;
        }

        .container {
            margin: 20px;
        }
        #none{
            display: none;
        }

        .input-alpha {
            position: relative;
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            width: 100%;
        }

        .input-alpha label {
            position: absolute;
            left: 17px;
            top: 15px;
            font-size: 14px;
            transition: all 0.1s ease-in-out;
            pointer-events: none;
            transform-origin: 0% 0%;
        }

        .input-alpha input {
            border: solid 1px #e6e6ea;
            height: 48px;
            width: 100%;
            padding: 16px;
            border-radius: 2px;
            box-shadow: inset 0px 0px 0px 0px #f00;
            -webkit-appearance: none;
            -moz-appearance: none;
            font-size: 14px;
            transition: all 0.1s ease-in-out;
        }

        .input-alpha input:focus {
            outline: 0;
            border: 1px solid #00f;
        }

        .input-alpha input:focus+label {
            color: #00a1de;
        }

        .input-alpha input:valid,
        .input-alpha input:-webkit-autofill {
            padding: 26px 32px 10px 16px;
        }

        .input-alpha input:valid+label,
        .input-alpha input:-webkit-autofill+label {
            top: 7px;
            transform: scale(0.8);
        }
    </style>

</head>

<body>
    <div class="container">
        <h2></h2>
       <!--  <form id="form1"> -->

            <div class="container" id="none">
                <div class="input-alpha">
                    <input type="text" required="required" value="" id="labelsID" />
                    <label>Label</label>
                </div>
            </div>


            <div class="form-group">
                <label for="domain">Domain</label>
                <select class="form-control" id="domain" name="domain" required>
                    <option>E-commerce</option>
                    <option>Pax</option>
                    <option>HR</option>
                </select>
            </div>


            <div class="form-group">
                <label for="group_manager">Group Manager</label>
                <input type="text" class="form-control" name="group_manager" id="gm" value="hein">
            </div>
            <div class="form-group">
                <label for="cost_center">Cost Center</label>
                <input type="text" class="form-control" name="cost_center" id="cc" value="pov">
            </div>
            <div class="form-group">
                <label for="name">Team Name</label>
                <input type="text" class="form-control" placeholder="Enter The Name" id="tm" value="CAM" required>
            </div>
            <div class="form-group">
                <label for="name">Associate Name</label>
                <input type="text" class="form-control" placeholder="Enter Name" name="name" id="an"  value="MT" required>
            </div>
            <div class="form-group">
                <label for="id">KLM Email</label>
                <input type="email" class="form-control" placeholder="Enter KLM Email" name="klm_email" id="ke" value="t@kl.com"
                    required>
            </div>
            <div class="form-group">
                <label for="description">Claim head</label>

            </div>
            <table class="table table-bordered" id="add_items_dynamic_field">
                <tr>
                    <td>
                        <select class="form-control" id="items1" name="items" required>

                            <option value="hotel">Hotel</option>
                            <option value="transport">Transport</option>
                            <option value="lunch">Lunch</option>
                            <option value="dinner">Dinner</option>
                            <option value="others">Others</option>
                        </select>
                    </td>
                    <td><input type="text" name="date" id="date_1" placeholder="MM/DD/YYY" class="form-control"
                            required /></td>
                    <td><input type="number" name="amount" id="amount1" placeholder="Enter Amount" class="form-control"
                            step="0.01" required /></td>
                    <td><input type="file" name="bills" id="bill1" class="form-control bills" required /></td>
                    <td><img id="photo"></td>
                    <td><button type="button" name="add" id="add" class="btn btn-success">Add Items</button></td>
                </tr>
            </table>
            <div class="form-group">
                <label for="remarks">Remarks</label>
                <textarea class="form-control" id="remarks" name="remarks" rows="3" >Read me for reference</textarea>
            </div>
            <div class="form-group">
                <div class="checkbox">
                    <label><input type="checkbox" name="remember" required>I Agree</label>
                </div>
            </div>
            <div class="form-group">
                <button type="submit" class="btn btn-default" onclick="allDataSubmit();"
                    style="background-color:#07a2de; color: #fff">Submit</button>
            </div>
    </div>
  <!--   </form> -->
    </div>
</body>
<script>
    $(document).ready(function () {
        var date_input = $('input[id=date_1]');
        var ToEndDate = new Date();
        var container = $('.bootstrap-iso form').length > 0 ? $('.bootstrap-iso form').parent() : "body";
        var options = {
            format: 'mm/dd/yyyy',
            endDate: ToEndDate,
            container: container,
            todayHighlight: true,
            autoclose: true,
        };
        date_input.datepicker(options);

        var i = 1;
        filesArray = [];

        /*$("#form1").submit(function (e) {
            return false;
        })*/
        $('#add').click(function () {
            i++;
            $('#add_items_dynamic_field').append('<tr id="row' + i + '"><td><select class="form-control" id="items' + i + '" name="items" required><option></option><option value="hotel">Hotel</option><option value="transport">Transport</option><option value="lunch">Lunch</option><option value="dinner">Dinner</option><option value="others">Others</option></select></td><td><input type="text" name="date[]" id="date_' + i + '" placeholder="MM/DD/YYY" class="form-control" required/></td><td><input type="number" name="amount" id="amount" placeholder="Enter Amount" class="form-control" step="0.01" required/></td><td><input type="file" name="bill" id="bills' + i + '" class="form-control bills" required/></td><td><button type="button" name="remove" id="' + i + '" class="btn btn-danger btn_remove">X</button></td></tr>');
            addingDatepicker(i);
        });
        $(document).on('click', '.btn_remove', function () {
            var button_id = $(this).attr("id");
            filesArray.splice(parseInt(button_id) - 1);
            $('#row' + button_id + '').remove();
        });
        $('#add_items_dynamic_field').on('change', 'input[type="file"]', handleFileSelect);

        function handleFileSelect(event) {
            var files = event.target.files;
            var id = $(event.target).attr('id');
            for (let i = 0; i < files.length; i++) {
                var reader = new FileReader();
                reader.onload = function (e) {
                    console.log(e.target.result);
                    var fileData = e.target.result;
                    filesArray.push(fileData);

                    //displaying image added today 
                    var arrayBufferView = new Uint8Array( fileData );
                    var blob = new Blob( [ arrayBufferView ], { type: "image/jpeg" } );
                    var urlCreator = window.URL || window.webkitURL;
                    var imageUrl = urlCreator.createObjectURL( blob );
                    var img = document.querySelector( "#photo" );
                    img.src = imageUrl;
                    //displaying image end added today
                }
                reader.readAsArrayBuffer(files[i]);
            }
        }

        function addingDatepicker(i) {
            console.log(i);
            var date_input = $('input[id=date_' + i + ']');
            var ToEndDate = new Date();
            var container = $('.bootstrap-iso form').length > 0 ? $('.bootstrap-iso form').parent() : "body";
            var options = {
                format: 'mm/dd/yyyy',
                endDate: ToEndDate,
                container: container,
                todayHighlight: true,
                autoclose: true,
            };
            date_input.datepicker(options);
        }
    });
    function getTableData() {
        var array = [];
        $('.bills').each(function (index, element) {
            let obj = {};
            obj.category = $('#items' + (index + 1)).val();
            obj.uploadedDate = $('#date_' + (index + 1)).val();
            obj.amount = $('#amount' + (index + 1)).val();
            obj.billImages = filesArray[index] || '';
            array.push(obj);
        });
        return array;
    }

    function allDataSubmit() {
        var request = {};
        request.id = "121899";
        request.costCenter = document.getElementById('cc').value;
        request.name = "Names";
        request.groupManager = document.getElementById('gm').value;
        request.mailId = document.getElementById('ke').value;
        request.description = document.getElementById('remarks').value;
        request.portfolio = document.getElementById('domain').value;
        //request.tableData = getTableData();
        //request.bills = getTableData();
        //var debitSubmiturl = "https://172.29.214.79/debitNotes";
        var debitSubmiturl = "http://172.29.214.79:8080/debitNotes"
        console.log("request" + JSON.stringify(request));
        console.log("file length is " + filesArray.length);
        $.ajax({
            type: "POST",
            url: debitSubmiturl,
            data: request,
            headers: {
                    'Content-Type': 'application/json'
                },

            success: function (data) {
                if (data) {
console.log("got success");
                }
            },
            error: function (jq, status, message) {
                console.log("error");
            }
        });


    }


    var dataCost =
        [
            {
                "id": "5cb844a67e5658d231550b98",
                "name": "xOps",
                "costcenter": "KCINSDPAX",
                "groupManager": "TMAN"
            },
            {
                "id": "5cb844c97e5658d231550b99",
                "name": "E-rce",
                "costcenter": "KCINSDECO",
                "groupManager": "DIA"
            }
        ];
</script>



</html>