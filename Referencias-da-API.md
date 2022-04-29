# Modulos
* ComponentDesign
    * [Gears](https://github.com/valtervg13/MechPy/wiki/Referencias-da-API)
    * Screws
    * Shafts
* Dynamic
* Static
* Units

# ComponentDesign
## Explicações
## Gears
O modulo gears é resposavel por...
> def Tr_from_H(H,n,unit = "RPM"):
    """
    Calcula o torque em Nm baseado na rotação e potência.

    Parameters
    ----------
    H : float
        Potência de eixo, em W (Entrar em kW implica saída em Nmm).
    n : float
        Rotação do eixo. Unidades RPM ou rad/s. Deve-se indicar a unidade utili
        zando o parâmetro `unit`
     unit : str, optional
        Unidade da rotação. The default is "RPM".

    Returns
    -------
    Tr : float
        Torque no eixo.

    """
    omega = rad_velocity(n,input_unit=unit,output_unit='rad/s')
    Tr = H/omega
    return Tr
> def Wt_from_Tr(Tr,d):
    """
    Calcula a carga transversal na engrenagem a partir do torque

    Parameters
    ----------
    Tr : Float
        Torque.
    d : Float
        Diametro nominal da engrenagem.

    Returns
    -------
    W_t : Float
        Carga transversal.

    """
    W_t = 2*Tr/d
    return W_t
> def Wt_from_H(H,d,n,unit="RPM"):
    """
    Força tranversal na engrenagem a partir da potência de eixo

    Parameters
    ----------
    H : float
        Potência de eixo, em W (Entrar em kW implica saída em Nmm).
    d : Float
        Diametro nominal da engrenagem.
    n : Float
        Rotação do eixo. Unidades RPM ou rad/s. Deve-se indicar a unidade utili
        zando o parâmetro `unit`
     unit : str, optional
        Unidade da rotação. The default is "RPM".

    Returns
    -------
    W_t : Float
        Força transversal.

    """
    omega = rad_velocity(n,input_unit=unit,output_unit='rad/s')
    W_t = 2*H/(omega*d)
    return W_t


> def min_pinion_N(m,k=1,phi=20):
    """
    Calcula o mínimo número de dentes no pinhão para evitar interferência

    Parameters
    ----------
    m : float
        Módulo transversa.
    k : TYPE, optional
        DESCRIPTION. The default is 1.
    phi : float, optional
        Angulo de pressão. The default is 20.

    Returns
    -------
    N: int
        Mínimo número de dentes do pinhão.

    """
    phi = np.deg2rad(phi)
    return mt.ceil((2*k/((1+2*m)*np.sin(phi)**2))*(m+np.sqrt(m**2+(1+2*m)*np.sin(phi)**2)))
> 

>> class SpurAGMA():
    """
    Modela engrenagens cilíndricas de dentes retos e helicoidais conforme 
    metodologia da AGMA.

    Parameters
    ----------
    F : float
        Largura de face em mm.
    P_t : float
        Passo transversal em mm.
    N_p : int
        N° de dentes do Pinhão.
    N_g : int
        N° de dentes da Coroa.
    poisson_p : float
        Coeficiente de Poisson do Material do Pinhão.
    poisson_g : float
        Coeficiente de Poisson do Material da Coroa.
    E_p : float
        Módulo de Young em GPa do Material do Pinhão.
    E_g : float
        Módulo de Young em GPa do Material da Coroa.
    Q_v : float
        Número de qualidade.
    n_p : TYPE
        DESCRIPTION.
    n_g : TYPE
        DESCRIPTION.
    N_cyc : int
        Número de ciclos para vida em fadiga.
    H_Bp : float
        Dureza Brinnel do pinhão.
    H_Bg : float
        Dureza Brinnel da Coroa.
    N_c : int, optional
        Número de dentes da cremalheira de fabricação. The default is 9999.
    r_c : float, optional
        Raio nominal da cremalheria de fabricação. The default is None.
    a_0 : float, optional
        Adendo admensional da cremalheira de fabricação. The default is 1.25.
    b_0 : float, optional
        Dedendo adimensional da cremalheira de fabricação. The default is 1.
    rho_a0 : TYPE, optional
        Raio de adoçamento da cremalheira de fabricação. The default is 0.25.
    x_0 :float, optional
        Folga adimensional de "backlash" da cremalheira de fabricação. The default is 0.
    phi_n : float, optional
        Angulo de pressão em deg. The default is 20.
    psi : float, optional
        Angulo de hélice em deg. The default is 0.
    delta_s_n : float, optional
        Parametro de modificação do dente. The default is 0.024.
    x : float, optional
        Modificador de adendo do dente. The default is 0.
    load : str, optional
        Ponto de carregamento do dente: 'tip' para ponta ou 'HPSTC' para 
        o ponto mais alto de contato em um único dente. The default is "tip".
    orientation : str, optional
        Tipo de engrenagem. 'internal' para internas e 'external' 
        para externas. The default is 'external'.
    coroamento : bol, optional
        Define se há uso de coroamento nos dentes. The default is False.
    detrimento_superficie : bol, optional
        Define se há presenseça de detrimento superfiical. The default is False.
    engrenamento : str, optional
        Define o tipo de engrenamento.
         -1 ou 'aberto': engranamento aberto;
         -2 ou 'fecahdo comercial': Unidades fechadas comerciais;
         -3 ou 'fechado preciso': Unidades fechadas de precisão;
         -4 ou 'fechado extra-preciso': Unidades fechadas extra-precisas.
        O padrão é 'aberto'.
    montagem_ajustada: bool, optional
        Define o tipo de mntagem. O padrão é Falso.
    tratamento : str, optional
        Define o tipo de tratamento superficial. The default is 'None'.
    fonte_potencia : str, optional
        Define o nível de choque esperado na fonte. The default is 'uniforme'.
    choque_maquina : str, optional
        Define o nível de choque esperado na máquina. The default is 'uniforme'.
    trust : float, optional
        Define o nível de confialbilidade adotado. The default is 99.99.
    temperatura : float, optional
        Temperatura de operação em °C. The default is 20.



        """
    def __init__(self,F,P_t,N_p,N_g,
                 poisson_p,poisson_g,E_p,E_g,
                 Q_v, n_p, n_g, N_cyc,
                 H_Bp,H_Bg,
                 N_c=9999,r_c=None,a_0 = 1.25,b_0=1,rho_a0=0.25,x_0 = 0,
                 phi_n=20,psi=0,
                 delta_s_n=0.024,x=0,
                 load = "tip", orientation = 'external',
                 coroamento = False, detrimento_superficie = False, 
                 engrenamento = 'aberto',montagem_ajustada=False,tratamento = 'None',
                 fonte_potencia = 'uniforme', choque_maquina = 'uniforme',
                 trust = 99.99, temperatura = 20):


            
        self.P = P_t
        self.F = F
        self.N_g = N_g
        self.N_p = N_p
        self.poisson_p = poisson_p
        self.poisson_g = poisson_g
        self.E_p = E_p*1e3
        self.E_g = E_g*1e3
        self.Q_v = Q_v
        self.n_p = n_p
        self.N_cyc = N_cyc
        self.H_Bp = H_Bp
        self.H_Bg = H_Bg
        self.phi_n = np.deg2rad(phi_n)
        self.psi = psi
        self.x = x
        self.delta_s_n = delta_s_n
        self.N_c = N_c
        self.rho_a0 = rho_a0
        self.loaf = load
        self.coroamento = coroamento 
        self.engrenamento = engrenamento
        self.montagem_ajustada = montagem_ajustada
        
        phi_n = np.deg2rad(phi_n)
        psi = np.deg2rad(psi)

        phi = np.arctan2(np.tan(phi_n),np.cos(psi))
        P = P_t/np.cos(psi)
        
        F = F*P #adimensional
        delta_s_n = F*delta_s_n
        
        #if psi == 0:
        m_g = N_g/N_p
        
        n_g = n_p/m_g
        
        self.n_g = n_g
        
        if r_c == None:
            r_c = N_c/(2*np.cos(psi))
            r_bc = r_c-b_0

        
        "Dimensões Pinhão"
        r_n = N_p/(2*np.cos(psi))
        a = P*adendum(P)
        b = P*dedendum(P)

        x_g = x - (delta_s_n)/(2*np.tan(phi_n))
        s_n = np.pi/2 + 2*x_g*np.tan(phi_n)
        
        r_a = (N_p/np.cos(psi) + 2*(1+x))/2
        r_b = r_n*np.cos(phi)

        self.r_n = r_n
        self.a = a
        self.b = b
        self.r_a = r_a

        self.r_b = r_b

        self.s_n = s_n
        
        
        
        "Dimensões Coroa"
        r_n2 = r_n*m_g
        a_2 = 1
        b_2 = 1.25
        c_2 = b_2-a_2
        r_r2 = r_n2-b_2
        r_b2 = r_b*m_g
        r_f2 = r_r2+c_2
        
        r_a2 = (N_g/np.cos(psi) + 2*(1-x))/2
        
        self.r_n2 = r_n2
        self.a_2 = a_2
        self.b_2 = b_2
        self.r_a2 = r_a2
        self.r_r2 = r_r2
        self.r_b2 = r_b2
        self.r_f2 = r_f2

        

        
        "Perfil de Involuta"
        
        C_r = (N_p+N_g)/(2*np.cos(psi))
        phi_r = (np.arccos((r_b2+r_b)/C_r) if orientation == 'external' 
                 else np.arccos((r_b2-r_b)/C_r))
        p_n = np.pi*np.cos(phi_n)
        p_b = 2*np.pi*r_b/N_p
        psi_b = np.arccos(p_n/p_b)
        
        
        C_6 = C_r*np.sin(phi_r)
        C_1 = (C_6 - (r_a2**2-r_b2**2)**0.5 if orientation == 'external' 
               else -(C_6 - (r_a2**2-r_b2**2)**0.5))
        C_3 = (C_6/(m_g+1) if orientation == 'external' 
               else C_6/(m_g-1))
        C_4 = C_1+p_b
        C_5 = (r_a**2-r_b**2)**0.5
        C_2 = C_5-p_b
        
        Z = C_5-C_1
        m_p = Z/p_b
        
        p_x = np.pi/np.sin(psi) if psi!=0 else 0
        
        m_F = F/p_x if psi!=0 else 0
        
        self.phi_r = phi_r
        self.psi_b = psi_b
        self.C_1 = C_1
        self.C_2 = C_2
        self.C_3 = C_3
        self.C_4 = C_4
        self.C_5 = C_5
        self.C_6 = C_6
        self.C_r = C_r
        self.Z= Z
        self.m_F = m_F
        self.m_p = m_p
        self.p_x = p_x
        
        "Comprimento Mínimo das Linhas de Contato"
        
        n_r = m_p%1
        n_a = m_F%1
        
        if psi == 0: #para engrenagens de dentes retor
            L_min = F
        
        elif n_a<=1-n_r: #engrenagens helicoidais
            L_min = (m_p*F-n_a*n_r*p_x)/np.cos(psi_b)
        else:
            L_min = (m_p*F-(1-n_a)*(1-n_r)*p_x)/np.cos(psi_b)
          
        "Partilhamento de Carga" 
        m_N = F/L_min
        
        "Angulo de Hélice de Operação"
        psi_r = np.arctan(np.tan(psi_b)/np.cos(phi_r))
        phi_nr = np.arcsin(np.cos(psi_b)*np.sin(phi_r))
        
        
        "Fator geométrico de resistência superficial I"
        d = ((2*C_r)/(m_g+1) if orientation == 'external'
             else (2*C_r)/(m_g-1))
        
        r_m1 = ((1/2)*(r_a+(C_r-r_a2)) if orientation== 'external'
                else (1/2)*(r_a-(C_r-r_a2)))
        
        "Raios de Giração"
        if psi!=0 and m_F > 1:
            rho_1 = (r_m1**2 - r_b**2)**0.5
            rho_2 = (C_6 - rho_1 if orientation=='external'
                     else C_6 + rho_1 )
        
        else:
            rho_1 = C_2
            rho_2 = (C_6 - rho_1 if orientation == 'external'
                     else C_6 + rho_1)
        self.rho_1 = rho_1
        self.rho_2 = rho_2
        
        "Fator de Sobreposição Helicoidal"
        if psi!=0 and m_F < 1:
            rho_m1 = (r_m1**2 - r_b**2)**0.5
            rho_m2 = (C_6 - rho_1 if orientation=='external'
                     else C_6 + rho_1)
            
            C_psi = (1-m_F*(1-(rho_m1*rho_m2*Z)/(rho_1*rho_2*p_n)))**0.5
            self.rho_m1 = rho_m1
            self.rho_m2 = rho_m2
            
        else:
            C_psi = 1
        
        
        self.C_psi = C_psi
        
        
        I = ((np.cos(phi_r)*C_psi**2)/
             (((1/rho_1)+(1/rho_2))*d*m_N) if orientation == 'external'
             else (np.cos(phi_r)*C_psi**2)/
             (((1/rho_1)-(1/rho_2))*d*m_N))
          
        self.I = I
        

        
        "Fator de geométrico de flexão J"
        if psi!=0:
            N_1v = N_p/(np.cos(psi)**3)
            r_1v = N_1v/2
            r_b1v = r_1v*np.cos(phi_n)
            r_a1v = r_1v+r_a-r_n
        else:
            N_1v = N_p
            r_1v = r_n
            r_b1v = r_b
   
            
        r_2v = r_1v*m_g
        r_b2v = r_b1v*m_g
        r_a2v = r_2v+r_a2-r_n2
            
            
        C_6v = (r_b2v+r_b1v)*np.tan(phi_nr)
        C_1v = (C_6v-(r_a2v**2-r_b2v**2)**0.5)
        C_4v = C_1v+p_n
        

        
        self.phi_nr =phi_nr
        self.r_1v =r_1v
        self.r_b1v =r_b1v
        self.r_2v =r_2v
        self.r_a2v =r_a2v
        self.r_b2v =r_b2v
        self.C_1v = {}
        self.C_4v = {}
        self.C_6v = {} 
        
        pinion_geometry = [N_p,r_n,r_a,r_b,n_p,'pinnion']
        gear_geometry = [N_g,r_n2,r_a2,r_b2,n_g,'gear']
        geometry_list = [pinion_geometry,
                         gear_geometry]

        self.m_p = {}
        self.tan_phi_nW = {}
        self.r_bv = {}
        self.phi_nL = {}
        self.phi_line = {}
        self.phi_n = {}
        self.phi_ni = {}
        self.phi_ns = {}
        self.lambda_nF = {}
        self.alpha = {}
        self.mu_n0 = {}
        self.r_nL = {}
        self.r_n_line = {}
        self.r_n0_line = {}
        self.lambd = {}
        self.theta_n0 = {} 
        self.theta_n = {} 
        self.beta_n = {} 
        self.eta_nF = {} 
        self.xi_nF = {} 
        self.h_f = {} 
        self.K_F = {} 
        self.K_S = {} 
        self.convergence_flag = {}       
        self.rho_min = {} 
        self.s_f = {} 
        self.H = {} 
        self.L = {} 
        self.M = {} 
        self.K_f = {} 
        self.Y = {} 
        self.J = {}
        self.K_v = {}
        self.V = {}
        self.V_max = {}
        self.Y_lewis = {}
        self.K_s = {}
        
        for geometry in geometry_list:
            N_i = geometry[0]
            r_i = geometry[1]
            r_ai = geometry[2]
            r_bi = geometry[3]
            n_i = geometry[4]
            tag = geometry[5]
            
            #Angulo de Pressão no Ponto de Aplicação
            if (psi !=0 and m_F>1) or (psi == 0 and load == "tip"):
                tan_phi_nW = ((r_a1v/r_b1v)**2-1)**0.5
            else:
                tan_phi_nW = C_4v/r_b1v  
                
            #Geometria virtual
            if psi!=0:
                N_v = N_i/(np.cos(psi)**3)
                r_v = N_v/2
                r_bv = r_v*np.cos(phi_n)

            else:
                N_v = N_i
                r_v = r_i
                r_bv = r_bi

            "Virtual cutter tool, cremalheira - appendix D"
            
            if psi != 0:
                N_0 = N_c/(np.cos(psi)**3)
                r_n0 = N_0/2
                r_nb0 = r_n0*np.cos(phi_n)

            else:
                N_0 = N_c
                r_n0 = r_c
                r_nb0 = r_bc
            

            self.x_0 = x_0
            s_n0= np.pi/2+2*x_0*np.tan(phi_n)
            
            r_s0 = r_n0 + a_0 + x_0 - rho_a0
            
            
            self.r_n0 = r_n0
            self.a_0 = a_0
            self.b_0 = b_0
            self.r_s0 = r_s0
            self.r_nb0 = r_nb0
            self.s_n0 = s_n0        
                
            
            "Angulos de Geração"
            inv_phi_n = np.tan(phi_n) - phi_n
            
            inv_phi_np = inv_phi_n + s_n/(2*r_v)
            
            phi_nL = tan_phi_nW - inv_phi_np
            
            r_nL = r_bv/np.cos(phi_nL)

            phi_ns = np.arccos(r_nb0/r_s0)
            
            inv_phi_np0 = inv_phi_n + s_n0/(2*r_n0)
            
            inv_phi_ns = np.tan(phi_ns)-phi_ns
            
            lambd = 2*(inv_phi_np0-inv_phi_ns-rho_a0/r_nb0)
            
            inv_phi_line = inv_phi_n + (2*(x_g+x_0)*np.tan(phi_n))/(N_v+N_0)
            phi_ni = (3*inv_phi_line)**0.33

            for i in range(10):
                phi_line = phi_ni + (inv_phi_line+phi_ni-np.tan(phi_ni))/(np.tan(phi_ni)**2)
                phi_ni = phi_line
            
            r_n_line = r_v*np.cos(phi_n)/np.cos(phi_line)
            r_n0_line = r_n0*np.cos(phi_n)/np.cos(phi_line)
                     
   
            "Curva de lewis"
            
            alpha_i = np.pi/2
            y = 1
            
            alpha_counter = 0
            max_it = 15
            convergence_flag = 0
            while abs(y) > 1e-3 and alpha_counter<=max_it:
                
                mu_n0 = np.arccos(r_n0_line*np.cos(alpha_i)/r_s0)-alpha_i
                
                K_S = r_n0_line*np.sin(alpha_i) - r_s0*np.sin(alpha_i+mu_n0)
                
                K_F = K_S - rho_a0
                
                theta_n0 = mu_n0 - lambd/2 + np.pi/N_0
                
                theta_n = N_0/N_v*theta_n0
                
                beta_n = alpha_i - theta_n
                
                xi_nF = r_n_line*np.sin(theta_n)+K_F*np.cos(beta_n)
                
                eta_nF = r_n_line*np.cos(theta_n)+K_F*np.sin(beta_n)
                
                #Altura da curva de Lewis
                h_f = r_nL - eta_nF
                
                y = 2*h_f*np.tan(beta_n) - xi_nF
                y_line = (2*h_f/(np.cos(beta_n)**2) - K_F*np.sin(beta_n)
                        +N_0/N_v*((r_n0_line*np.sin(alpha_i)/(r_s0*np.sin(alpha_i+mu_n0)))-1)
                        *(2*xi_nF*np.tan(beta_n)-eta_nF-(2*h_f)/np.cos(beta_n)**2)
                        -r_n0_line*(np.cos(alpha_i)-np.sin(alpha_i)/np.tan(alpha_i+mu_n0))
                        *((1+np.sin(beta_n)**2)/np.cos(beta_n)))                    
                
                alpha = alpha_i - y/y_line
                alpha_i = alpha
                alpha_counter +=1
                
                if alpha_counter >= max_it-1:
                    #print('Erro de Convergência para Alpha!!')
                    convergence_flag = 1

            
            #raio de adoçamento mínimo
            rho_min = (rho_a0 + 
                       ((r_n0_line-r_s0)**2)/
                       (r_n_line*r_n0_line/
                        (r_n_line+r_n0_line)-(r_n0_line-r_s0)))

            
            #Fator helicoidal
            if psi!=0 and m_F>1:
                omega = np.rad2deg(np.arctan(np.tan(psi)*np.sin(phi_n)))
                C_h = 1/(1-((omega/100)*(1-omega/100)))**0.5
            else:
                C_h = 1
                
            #Espessura crítica da curva de Lewis
            s_f = abs(2*xi_nF)

            
            #Fator de Forma:
            H = 0.331-0.436*phi_n
            L = 0.324-0.492*phi_n
            M = 0.261+0.545*phi_n

            
            K_f = H +((s_f/rho_min)**L)*((s_f/h_f)**M)

            #Fator de ANgulo de Hélice
            if psi!=0 and m_F>1:
                K_psi = np.cos(psi_r)*np.cos(psi) 
            else:
                K_psi = 1
                     
            #Fator Y:
            Y = K_psi/((np.cos(phi_nL)/np.cos(phi_nr))
                   *((6*h_f/(s_f**2*C_h))-np.tan(phi_nL)/s_f))
            

            #Fator de Forma:
            J = (Y*C_psi/(K_f*m_N))
      
            
            "Fator Dinâmico K_v"
            
            V = abs(np.pi*n_i*(r_n/P)/6)
            B = 0.25*(12-Q_v)**(2/3)
            A = 50+56*(1-B)
            
            K_v = ((A+np.sqrt(V))/A)**B
            
            V_max = (A + (Q_v - 3))**2
            
            
            "Fator de Tamanho"

            F = F/P
            
            u = ((s_f/P)**2)/(4*h_f/P)
            Y_lewis  = 2*u*P/3
            
            #Shigley:
            K_s = 1.192*((F*Y_lewis**0.5)/P)**0.0535
            
            #AGMA
            if K_s < 1:
                K_s = 1

            self.C_1v[tag] = C_1v
            self.C_4v[tag] = C_4v
            self.C_6v[tag] = C_6v
            self.m_p[tag] = m_p
            self.tan_phi_nW[tag] = tan_phi_nW
            self.r_bv[tag] = r_bv
            self.phi_nL[tag] = phi_nL
            self.phi_line[tag] = phi_line
            self.phi_n[tag] = phi_n
            self.phi_ni[tag] = phi_ni
            self.phi_ns[tag] = phi_ns
            self.lambda_nF[tag] = lambd
            self.alpha[tag] = alpha
            self.mu_n0[tag] = mu_n0
            self.r_nL[tag] = r_nL
            self.r_n_line[tag] = r_n_line
            self.r_n0_line[tag] = r_n0_line
            self.lambd[tag] = lambd
            self.theta_n0[tag] = theta_n0
            self.theta_n[tag] = theta_n
            self.beta_n[tag] = beta_n
            self.eta_nF[tag] = eta_nF
            self.xi_nF[tag] = xi_nF
            self.h_f[tag] = h_f
            self.K_F[tag] = K_F
            self.K_S[tag] = K_S
            self.convergence_flag[tag] = convergence_flag         
            self.rho_min[tag] = rho_min
            self.s_f[tag] = s_f
            self.H[tag] = H
            self.L[tag] = L
            self.M[tag] = M
            self.K_f[tag] = K_f
            self.Y[tag] = Y
            self.J[tag] = J
            self.K_v[tag] = K_v
            self.V[tag] = V
            self.V_max[tag] = V_max
            self.Y_lewis[tag] = Y_lewis
            self.K_s[tag] = K_s
        
        
        "Fator de Condição de Superfície"
        if detrimento_superficie == True:
            C_f = 1.5
        else:
            C_f = 1
        
        self.C_f = C_f
        
        "Fator de Distribuição de Carga K_m"
        lookup = {1:'aberto',
                  2:'fechado comercial',
                  3:'fechado preciso',
                  4:'fechado extra-preciso'
                  }
        
        if type(engrenamento) is int:
            engrenamento = lookup[engrenamento]
        
        condition = ((F/(2*r_n/P)) <= 2) and (F <= 40)

        if condition == True:
            C_mc = 1 if coroamento == False else 0.8
            C_pf = (F/(10*2*r_n/P) - 0.025 if F <= 1
                    else F/(10*2*r_n/P) - 0.0375 + 0.0125*F if F<= 17                           
                    else F/(10*2*r_n/P) - 0.1109 + 0.0207*F - 0.00338* F**2)
            C_pm = 1 #ALTERAR PARA A PARTE 2
            C_ma_dic = {'aberto' : [0.247,0.0167,-0.765e-4],
                        'fechado comercial' : [0.127,0.0158,-0.930e-4],
                        'fechado preciso' : [0.0675,0.0128,-0.926e-4],
                        'fechado extra-preciso' : [0.00360,0.0102,-0.822e-4]}
            A = C_ma_dic[engrenamento.lower()][0]
            B = C_ma_dic[engrenamento.lower()][1]
            C = C_ma_dic[engrenamento.lower()][2]              
            C_ma = A+B*F+C*F**2
            C_e = 0.8 if montagem_ajustada else 1

            K_m = 1+C_mc*(C_pf*C_pm+C_ma*C_e)
            
        else:
            K_m = 1
            
        
        self.K_m = K_m
            
        "Fator de Razaõ de Dureza"
        if m_g >= 1:
            C_H = 1
            
                             
        elif 1/(H_Bp/H_Bg) >= 1.2: 
            if 1/(H_Bp/H_Bg) > 1.7:
                A_line = 0.00698
            else:
                A_line = (9.98e-3*(H_Bp/H_Bg)-8.29e-3)
            C_H = 1 + A_line*(1/m_g - 1)
            
        else:
            C_H = 1
        
        self.C_H = C_H
        
        "Fator de Sobrecarga"
        over_dic = {'uniforme': {'uniforme': 1,
                                 'leve': 1.25,
                                 'intenso': 1.75},
                    'leve' : {'uniforme': 1.25,
                                 'leve': 1.5,
                                 'intenso': 2},
                    'medio': {'uniforme': 1.5,
                                 'leve': 1.5,
                                 'intenso': 2.25}}
        
        pot_key = fonte_potencia.lower().replace('é','e')
        machine_key = choque_maquina.lower().replace('é','e')
        
        if len(pot_key.split())>1:
            pot_key = pot_key.split()[1]
            
        if len(machine_key.split())>1:
            machine_key = machine_key.split()[1]
            
        K_0 = over_dic[pot_key][machine_key]
        
        self.K_0 = K_0
        
        "Fatores de Ciclagem de Tensão"
        
        #Y_N
        Y_N = {}
        
        if N_cyc < 3e6:
            if tratamento.lower() == 'nitretado':
                Y_N['pinnion'] = 4.9404*N_cyc**-0.1045
            elif tratamento.lower()[0:11] == 'carbonetado':
                Y_N['pinnion'] = 6.1514*N_cyc**-0.1192
            elif abs(H_Bp-160) < abs(H_Bp-250) and abs(H_Bp-160) < abs(H_Bp-400):
                Y_N['pinnion'] = 2.3194*N_cyc**-0.0538
            elif abs(H_Bp-250) < abs(H_Bp-160) and abs(H_Bp-250) < abs(H_Bp-400):
                Y_N['pinnion'] = 4.9404*N_cyc**-0.1045
            else:
                Y_N['pinnion'] = 9.4518*N_cyc**-0.148
        else:
            Y_N['pinnion'] = 1.3558*N_cyc**-0.0178 #Mais conservadora
        
        if N_cyc < 3e6:
            if tratamento.lower() == 'nitretado':
                Y_N['gear'] = 4.9404*N_cyc**-0.1045
            elif tratamento.lower()[0:11] == 'carbonetado':
                Y_N['gear'] = 6.1514*N_cyc**-0.1192
            elif abs(H_Bg-160) < abs(H_Bg-250) and abs(H_Bg-160) < abs(H_Bg-400):
                Y_N['gear'] = 2.3194*N_cyc**-0.0538
            elif abs(H_Bg-250) < abs(H_Bg-160) and abs(H_Bg-250) < abs(H_Bg-400):
                Y_N['gear'] = 4.9404*N_cyc**-0.1045
            else:
                Y_N['gear'] = 9.4518*N_cyc**-0.148
        else:
            Y_N['gear'] = 1.3558*N_cyc**-0.0178 #Mais conservadora
            
            
        self.Y_N = Y_N
            
        #Z_N
        if N_cyc < 1e7:
            if tratamento.lower() == 'nitretado':
                Z_N = 1.249*N_cyc**-0.0138
            else:
                Z_N = 2.466*N_cyc**-0.056
        else:
            Z_N = 1.4488*N_cyc**-0.023 #Mais conservadora
        
        self.Z_N = Z_N
            
        "Coeficiente Elástico C_p"
        
        C_p = np.sqrt(1/(np.pi*((1-poisson_p**2)/(self.E_p)+(1-poisson_g**2)/(self.E_g))))
        
        self.C_p = C_p 
        
        "Fator de Confiabilidade"
        
        if trust == 99.99:
            K_r = 1.5
        elif trust == 99.9:
            K_r = 1.25
        elif trust == 99:
            K_r = 1
        elif trust == 90:
            K_r = 0.85
        elif trust > 50 and trust <99:
            K_r = 0.658-0.0759*np.log(1-trust/100)
        elif trust > 99:
            K_r = 0.5-0.109*np.log(1-trust/100)
        else:
            print('Confiabilidade Muito Baixa!!!')
        
        self.K_r = K_r
        
        "Fator de Temperatura"
        if temperatura <= 120:
            K_T = 1
        else:
            K_T = 1.5
        
        self.K_T = K_T
        
        "Espessura de Aro"
        self.K_B = 1




