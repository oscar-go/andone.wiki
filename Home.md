func.set_canvas_text    = function(){
        var text_arr    = ['initial', 'number'];
        $.each(text_arr, function(key, val){
            var text_data   = func.uniform_data[val];
            var shape       = func.canvas_data_front[val];
            var shape_back       = func.canvas_data_back[val];

            //##### 위치 조정 #####//
            //== 상의 앞 ==//
            shape.absolutePosition({
                x   : func.uniform_data[val].front.x,
                y   : func.uniform_data[val].front.y
            });

            //== 상의 뒤 ==//
            shape_back.absolutePosition({
                x   : func.uniform_data[val].back.x,
                y   : func.uniform_data[val].back.y
            });

            //##### 텍스트 변경 #####//
            //== 상의 앞 ==//
            shape.text(text_data.front.text);

            //== 상의 뒤 ==//
            shape_back.text(text_data.back.text);

            //##### 폰트 크기 변경 #####//
            //== 상의 앞 ==//
            shape.fontSize(text_data.front.size);

            //== 상의 뒤 ==//
            shape_back.fontSize(text_data.back.size);

            //##### 자간 변경 #####//
            //== 상의 앞 ==//
            shape.letterSpacing( Number(text_data.front.spacing) );

            //== 상의 뒤 ==//
            shape_back.letterSpacing( Number(text_data.back.spacing) );

            //##### 폰트 곡면 변경 #####//
            //== 상의 앞 ==//
            if(shape.getClassName()=='TextPath'){
                var path_width  = Number(func.canvas_data_front.width);
                if(text_data.front.curved!=0){
                    path_width  = shape.getTextWidth();
                }

                shape.data('M 0 0 Q '+(path_width/2)+' '+text_data.front.curved*-1+', '+path_width+' 0');
            }

            //== 상의 뒤 ==//
            if(shape_back.getClassName()=='TextPath'){
                var path_width  = Number(func.canvas_data_back.width);
                if(text_data.back.curved!=0){
                    path_width  = shape_back.getTextWidth();
                }

                shape_back.data('M 0 0 Q '+(path_width/2)+' '+text_data.back.curved*-1+', '+path_width+' 0');
            }

            //##### 폰트 종류 변경 #####//
            //== 상의 앞 ==//
            shape.fontFamily(text_data.front.family);

            //== 상의 뒤 ==//
            shape_back.fontFamily(text_data.back.family);

            //##### 테두리 굵기 변경(yoni) #####//
            //== 상의 앞 ==//
            shape.strokeWidth(func.uniform_data.stroke);
            shape.strokeWidth(text_data.front.strokewidth);

            //== 상의 뒤 ==//
            shape_back.strokeWidth(func.uniform_data.stroke);
            shape_back.strokeWidth(text_data.back.strokewidth);

            //##### 색상 변경 #####//
            //== 상의 앞 ==//
            shape.fill(text_data.front.fill);

            //== 상의 뒤 ==//
            shape_back.fill(text_data.back.fill);

            //##### 테두리 굵기 변경 #####//
            //== 상의 앞 ==//
            shape.stroke(text_data.front.stroke);

            //== 상의 뒤 ==//
            shape_back.stroke(text_data.back.stroke);

            //##### visible #####//
            if(text_data.front.visible=='on'){
                shape.show();
            } else {
                shape.hide();
            }

            if(text_data.back.visible=='on'){
                shape_back.show();
            } else {
                shape_back.hide();
            }

            console.log(text_data.front.spacing);
            //##### 렌더링 #####//
            func.canvas_data_front.layer.draw();
            func.canvas_data_back.layer.draw();
        });

        //##### 하의 설정 #####//
        var bottom_shape    = func.canvas_bottom_data.number;
        var bottom_shape_back    = func.canvas_bottom_data_back.number;

        //== 위치 조정 ==/
        // 앞 //
        bottom_shape.absolutePosition({
            x   : func.uniform_data.bottom.front.number.x,
            y   : func.uniform_data.bottom.front.number.y
        });

        // 뒤 //
        bottom_shape_back.absolutePosition({
            x   : func.uniform_data.bottom.back.number.x,
            y   : func.uniform_data.bottom.back.number.y
        });

        //== 텍스트 변경 ==//
        // 앞 //
        bottom_shape.text(func.uniform_data.number.front.text);

        // 뒤 //
        bottom_shape_back.text(func.uniform_data.number.front.text);

        //== 자간 변경 ==//
        //== 앞 ==//
        bottom_shape.letterSpacing(Number(func.uniform_data.number.front.spacing));

        //== 뒤 ==//
        bottom_shape_back.letterSpacing(Number(func.uniform_data.number.front.spacing));

        //== 폰트 종류 변경 ==//
        //== 앞 ==//
        bottom_shape.fontFamily(func.uniform_data.number.front.family);

        //== 뒤 ==//
        bottom_shape_back.fontFamily(func.uniform_data.number.front.family);

        //== 색상 변경 ==//
        // 앞 //
        bottom_shape.fill(func.uniform_data.number.front.fill);

        // 뒤 //
        bottom_shape_back.fill(func.uniform_data.number.front.fill);

        //== 테두리 색상 변경 ==//
        // 앞 //
        bottom_shape.stroke(func.uniform_data.number.front.stroke);

        // 뒤 //
        bottom_shape_back.stroke(func.uniform_data.number.front.stroke);

        //##### visible #####//
        //== 하의 앞 ==//
        // 텍스트 //
        if(func.uniform_data.bottom.front.number.visible=='on'){
            bottom_shape.show();
            func.canvas_bottom_data.number_tr.show();
        } else {
            bottom_shape.hide();
            func.canvas_bottom_data.number_tr.hide();
        }

        //== 하의 뒤 ==//
        // 텍스트 //
        if(func.uniform_data.bottom.back.number.visible=='on'){
            bottom_shape_back.show();
            func.canvas_bottom_data_back.number_tr.show();
        } else {
            bottom_shape_back.hide();
            func.canvas_bottom_data_back.number_tr.hide();
        }

        //== 렌더링 ==//
        func.canvas_bottom_data.layer.draw();
        func.canvas_bottom_data_back.layer.draw();
    };````