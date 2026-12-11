mv "Pen Plotter" "Assignment-1-Pen-Plotter"

for folder in \
"Assignment-1-Pen-Plotter" \
"Assignment-2-2.5-DOF-System" \
"Assignment-3-Mechanism" \
"Assignment-4-Four-Bar-Mechanism" \
"Assignment-5-Motor-Speed-Control"
do
    mkdir -p "$folder/Images" "$folder/Files"
    touch "$folder/README.md"
done