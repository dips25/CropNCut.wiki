Welcome to the CropNCut wiki!

### Pick Image

`val pickImageLauncher =`
`registerForActivityResult(ActivityResultContracts.GetContent()) `
`{ uri ->`
            `uri?.let {`
                `//imageView.setImageURI(it)   // use the selected image`

                `val i = Intent(this@PickImageActivity,MainActivity::class.java)`
                `i.putExtra("uri",uri.toString())`
                `startActivity(i)`


            `}`
        `}`

 `val pickBtn:Button = findViewById(R.id.img_pick)`
        `pickBtn.setOnClickListener {`

            `val intent = Intent(Intent.ACTION_PICK)`
            `intent.type = "image/*"`
            `pickImageLauncher.launch("image/*")`

        `}`

### Open CropView

 `intent?.let {`

            `val uri = it.getStringExtra("uri")`
            `val bitmap = MediaStore.Images.Media.getBitmap(contentResolver, Uri.parse(uri))`

            `val rotate:ImageView = findViewById(R.id.ic_rotate)`
            `val move:ImageView = findViewById(R.id.move)`
            `val erase:ImageView = findViewById(R.id.erase)`
            `val scale:ImageView = findViewById(R.id.scale)`
            `val undo:ImageView = findViewById(R.id.ic_undo)`
            `val redo:ImageView = findViewById(R.id.ic_redo)`

            `val save:ImageView = findViewById(R.id.ic_save)`
            `val seekHolder:LinearLayout = findViewById(R.id.seek_holder)`
            `val rubberSeekBar:SeekBar = findViewById(R.id.rubber_seek_bar)`


            `val surfaceView:MyDrawingSurfaceView = findViewById(R.id.surface_view)`
`//        val move: ImageView = findViewById(R.id.move)`
`//        val erase: ImageView = findViewById(R.id.erase)`

            `//val bmp = BitmapFactory.decodeResource(resources,R.drawable.img3)`
            `surfaceView.setImage(bitmap)`
            `surfaceView.setMode(CropMode.ERASE)`
            `erase.isSelected = true`
            `seekHolder.visibility = View.VISIBLE`

            `undo.setOnClickListener {`

                `surfaceView.undo()`
            `}`

            `redo.setOnClickListener {`

                `surfaceView.redo()`
            `}`


            `scale.setOnClickListener {`

                `scale.isSelected = true`
                `move.isSelected = false`
                `erase.isSelected = false`

                `surfaceView.setMode(CropMode.SCALE)`
                `seekHolder.visibility = View.GONE`
            `}`

            `rotate.setOnClickListener {`

                `scale.isSelected = false`
                `move.isSelected = false`
                `erase.isSelected = false`

                `surfaceView.rotate()`
                `seekHolder.visibility = View.GONE`
            `}`

            `move.setOnClickListener {`

                `scale.isSelected = false`
                `move.isSelected = true`
                `erase.isSelected = false`

                `surfaceView.setMode(CropMode.MOVE)`
                `seekHolder.visibility = View.GONE`
            `}`

            `erase.setOnClickListener {`

                `scale.isSelected = false`
                `move.isSelected = false`
                `erase.isSelected = true`

                `surfaceView.setMode(CropMode.ERASE)`
                `seekHolder.visibility = View.VISIBLE`
            `}`

            `save.setOnClickListener {`

                `surfaceView.saveImage(applicationContext)`
                `seekHolder.visibility = View.GONE`


            `}`

            `rubberSeekBar.max = max`

            `rubberSeekBar.setOnSeekBarChangeListener(object:SeekBar.OnSeekBarChangeListener{`
                `override fun onProgressChanged(p0: SeekBar?, p1: Int, p2: Boolean) {`

                    `val value:Int = min + p1 * (max - min) / rubberSeekBar.max`
                    `surfaceView.setEraserSize(value.toFloat())`

                `}`

                `override fun onStartTrackingTouch(p0: SeekBar?) {`


                `}`

                `override fun onStopTrackingTouch(p0: SeekBar?) {`


                `}`


            `})`


        `}`

<img width="720" height="1650" alt="Screenshot_20260515_165535" src="https://github.com/user-attachments/assets/c71fce3d-9032-4392-9f85-09a3eeef3baf" />
<img width="720" height="1650" alt="Screenshot_20260515_165615" src="https://github.com/user-attachments/assets/eaf4f76f-db2b-47d3-aac6-5daf26e448f3" />
<img width="720" height="1650" alt="Screenshot_20260515_165637" src="https://github.com/user-attachments/assets/d52cde9f-9579-4ea7-8000-0896519cea44" />
<img width="720" height="1650" alt="Screenshot_20260515_165705" src="https://github.com/user-attachments/assets/5c6cc47a-dbfe-415f-bbaa-1b52d4575193" />
<img width="720" height="1650" alt="Screenshot_20260515_165427" src="https://github.com/user-attachments/assets/9cfde344-2925-4c6a-87ce-02c5a8f57375" />

