<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <title></title>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/css/bootstrap.min.css"
        integrity="sha384-GJzZqFGwb1QTTN6wy59ffF1BuGJpLSa9DkKMp0DgiMDm4iYMj70gZWKYbI706tWS" crossorigin="anonymous">
</head>

<body>
    <script src="https://sdk.amazonaws.com/js/aws-sdk-2.410.0.min.js"></script>
    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"
        integrity="sha384-q8i/X+965DzO0rT7abK41JStQIAqVgRVzpbzo5smXKp4YfRvH+8abtTE1Pi6jizo"
        crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.6/umd/popper.min.js"
        integrity="sha384-wHAiFfRlMFy6i5SRaxvfOCifBUQy1xHdJ/yoi7FRNXMRBu5WHdZYu1hA6ZOblgut"
        crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.2.1/js/bootstrap.min.js"
        integrity="sha384-B0UglyR+jN6CkvvICOB2joaf5I4l3gm9GU6Hc1og6Ls7i6U/mkkaduKaBhlAXv9k"
        crossorigin="anonymous"></script>
    <script type="text/javascript">
        $(document).ready(function () {
            $(".dropdown-item").on('click', function () {
                var v = $(this).text();
                $.each($('tbody').children(), function (_, tr) {
                    console.log(tr);
                    if ($(tr).find('td')[2].textContent == v) {
                        $(tr).show();
                    } else {
                        $(tr).hide();
                    }
                });
            });
            $("#ok").on('click', function () {
                var list = $.makeArray($('[name=test]:checked'));
                $.each(list,function(_,data){
                    console.log($(this).parent('label').text().trim());
                });
            });
        });
        var show = true;

        function showCheckboxes() {
            var checkboxes =
                document.getElementById("checkBoxes");

            if (show) {
                checkboxes.style.display = "block";
                show = false;
            } else {
                checkboxes.style.display = "none";
                show = true;
            }
        } 
    </script>
    <table class="table">
        <thead>
            <tr>
                <th scope="col">#</th>
                <th scope="col">
                    <a class="dropdown-toggle" data-toggle="dropdown" href="#" role="button" aria-haspopup="true"
                        aria-expanded="false">First</a>
                    <div class="dropdown-menu">
                        <div>
                            <label for="first"><input type="checkbox" id="first" name="test" />checkBox1</label>
                        </div>
                        <div>
                            <label for="second"><input type="checkbox" id="second" name="test" />checkBox2</label>
                        </div>
                        <div>
                            <label for="third"><input type="checkbox" id="third" name="test" />checkBox3</label>
                        </div>
                        <button type="button" class="btn btn-outline-primary btn-sm" id="ok">OK</button>
                        <button type="button" class="btn btn-outline-secondary btn-sm">Cancel</button>
                    </div>
                </th>
                <th scope="col">Last</th>
                <th scope="col">
                    <a class="dropdown-toggle" data-toggle="dropdown" href="#" role="button" aria-haspopup="true"
                        aria-expanded="false">Handle</a>
                    <div class="dropdown-menu">
                        <a class="dropdown-item" href="javascript:void(0);">@mdo</a>
                        <a class="dropdown-item" href="javascript:void(0);">@fat</a>
                        <a class="dropdown-item" href="javascript:void(0);">@twitter</a>
                    </div>
                </th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <th scope="row">1</th>
                <td>Mark</td>
                <td>Otto</td>
                <td>@mdo</td>
            </tr>
            <tr>
                <th scope="row">2</th>
                <td>Jacob</td>
                <td>Thornton</td>
                <td>@fat</td>
            </tr>
            <tr>
                <th scope="row">3</th>
                <td>Larry</td>
                <td>the Bird</td>
                <td>@twitter</td>
            </tr>
        </tbody>
    </table>

</body>

</html>