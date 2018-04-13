wannier90.win

    num_wann =    a number
    num_bands = a number = NBANDS
    dis_num_iter = a number
    num_iter        = a number
    use_bloch_phases = F
    Begin Projections
    (e.g.) Cu:l=0;l=1;l=2
    (e.g.) Fe:l=0;l=2
    (e.g.) O:sp3
    End Projections
    dis_froz_max  = 12
    dis_froz_min  = -3
    dis_win_max  = 30
    dis_win_min  = -40

    #restart
    restart = wannierise
    band structure

    #plot
    restart = plot
    bands_plot = T
    bands_num_points = 50
    begin kpoint_path
    G 0.0 0.0 0.0 Z 0.0 0.0 0.5
    Z 0.0 0.0 0.5 U 0.5 0.0 0.5
    end kpoint_path
    write_tb = true
    #write_hr = true
    write_xyz=.TRUE.
    use_ws_distance = .TRUE. or .FALSE.


INCAR

    ISTART = 1
    NBANDS
    LWANNIER90 = .TRUE. 
    ALGO = None (If you have a WAVECAR).
    
* Check POTCAR