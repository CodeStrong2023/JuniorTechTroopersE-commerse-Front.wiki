### Servicios

El proyecto cuenta con varios servicios que conectan el frontend con el backend y servicios externos.

- **AuthService**: Maneja la autenticación, login, registro y cierre de sesión.
- **HospedajeService**: Maneja la creación y obtención de hospedajes.
- **ImageUploadService**: Sube imágenes a Firebase Storage y devuelve la URL de acceso.
- **LocationService**: Se conecta a una API externa para obtener localidades y provincias de Argentina.

---

### API Externa

Se utiliza una API para obtener localidades y provincias de Argentina en el formulario de registro. Este servicio de autocompletado mejora la experiencia de usuario en la selección de ubicaciones.

- **Endpoint**: [https://apis.datos.gob.ar/georef/api/localidades](https://apis.datos.gob.ar/georef/api/localidades)
- **Uso**: Se emplea en el campo de ubicación en el formulario de registro para sugerir localidades.

---

### Deploy con Firebase Hosting

El despliegue de la aplicación se realiza en Firebase Hosting.

**Pasos para el despliegue**:

1. Instalar Firebase CLI: `npm install -g firebase-tools`
2. Iniciar sesión en Firebase: `firebase login`
3. Inicializar Firebase en el proyecto: `firebase init`
4. Compilar la aplicación Angular: `ng build --prod`
5. Desplegar en Firebase: `firebase deploy`

---

### Código de Servicios

#### AuthService

```typescript
@Injectable({
  providedIn: 'root'
})
// Servicio que se encarga de la autenticación de los usuarios (registro, login, perfil y logout)
export class AuthService {

  private baseUrl = 'http://localhost:8080/auth';
  private profileUrl = 'http://localhost:8080/users/perfil';
  private token: string | null = null;

  constructor(private http: HttpClient) {}

  register(user: any): Observable<any> {
    return this.http.post(`${this.baseUrl}/register`, user, {
      headers: new HttpHeaders({ 'Content-Type': 'application/json' })
    });
  }

  login(credentials: { username: string, password: string }): Observable<any> {
    return this.http.post(`${this.baseUrl}/login`, credentials, {
      headers: new HttpHeaders({ 'Content-Type': 'application/json' })
    }).pipe(
      tap((response: any) => {
        this.token = response.token || null;
        if (this.token) {
          localStorage.setItem('jwt_token', this.token);
        }
      })
    );
  }

  getProfile(): Observable<any> {
    const token = this.getToken();
    if (!token) {
      throw new Error('Token not found, please login.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`
    });
    return this.http.get(this.profileUrl, { headers });
  }

  getToken(): string | null {
    return this.token || localStorage.getItem('jwt_token');
  }

  logout(): void {
    this.token = null;
    localStorage.removeItem('jwt_token');
  }

  isAuthenticated(): boolean {
    return !!this.getToken();
  }
}
```
#### HomeService
```typescript

import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { Home } from '../../model/home';

@Injectable({
  providedIn: 'root'
})
export class HomeService {

  private apiUrl = 'http://localhost:8080/home';

  constructor(private http: HttpClient) {}

  getHospedajes(): Observable<Home[]> {
    return this.http.get<Home[]>(this.apiUrl);
  }
}
```
#### HospedajeService
```TypeScript



import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { DestinoDTO } from '../../model/destino-DTO';
import { DestinoSeleccionadoDTO } from '../../model/destino-seleccionado-DTO';
import { Hospedaje } from '../../model/hospedaje';
import { AuthService } from '../auth/auth.service';

@Injectable({
  providedIn: 'root'
})
export class HospedajeService {

  private baseUrl = 'http://localhost:8080/hospedaje';

  constructor(private http: HttpClient, private authService: AuthService) {}

  createHospedaje(hospedaje: any): Observable<any> {
    const token = this.authService.getToken();
    if (!token) {
      throw new Error('Usuario no autenticado. Por favor, inicia sesión.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    });
    return this.http.post(this.baseUrl, hospedaje, { headers });
  }

  getHospedajesByUser(): Observable<Hospedaje[]> {
    const token = this.authService.getToken();
    if (!token) {
      throw new Error('Usuario no autenticado. Por favor, inicia sesión.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`
    });
    return this.http.get<Hospedaje[]>(this.baseUrl, { headers });
  }

  getDestinosHospedajes(): Observable<DestinoDTO[]> {
    const token = this.authService.getToken();
    if (!token) {
      throw new Error('Usuario no autenticado. Por favor, inicia sesión.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`
    });
    return this.http.get<DestinoDTO[]>(`${this.baseUrl}/destinos`, { headers });
  }

  getHospedajeSeleccionado(hospedajeToken: string): Observable<DestinoSeleccionadoDTO> {
    const token = this.authService.getToken();
    if (!token) {
      throw new Error('Usuario no autenticado. Por favor, inicia sesión.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`
    });
    return this.http.get<DestinoSeleccionadoDTO>(`${this.baseUrl}/destinos/${hospedajeToken}`, { headers });
  }

  getHospedajesFiltrados(locality: string, date: string): Observable<Hospedaje[]> {
    const token = this.authService.getToken();
    if (!token) {
      throw new Error('Usuario no autenticado. Por favor, inicia sesión.');
    }
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`
    });
    return this.http.get<Hospedaje[]>(`${this.baseUrl}/destinos?locality=${locality}&date=${date}`, { headers });
  }
}
```

#### ImagesService
```TypeScript




import { Injectable } from '@angular/core';
import { getDownloadURL, ref, uploadBytesResumable } from 'firebase/storage';
import { Storage } from '@angular/fire/storage';

@Injectable({
  providedIn: 'root'
})
export class ImagesService {

  constructor(private storage: Storage) {}

  uploadImage(file: File): Promise<string> {
    return new Promise((resolve, reject) => {
      const filePath = `images/${Date.now()}_${file.name}`;
      const storageRef = ref(this.storage, filePath);
      const uploadTask = uploadBytesResumable(storageRef, file);

      uploadTask.on('state_changed', 
        (snapshot) => {},
        (error) => reject(error),
        () => {
          getDownloadURL(uploadTask.snapshot.ref).then((downloadURL) => {
            resolve(downloadURL);
          });
        }
      );
    });
  }
}
```
#### FiltroService
```TypeScript


import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

@Injectable({
  providedIn: 'root'
})
export class FiltroService {

  private apiUrl = 'https://apis.datos.gob.ar/georef/api/localidades';

  constructor(private http: HttpClient) { }

  getAutocompleteSuggestions(query: string): Observable<any[]> {
    return this.http.get<any>(`${this.apiUrl}?nombre=${query}&max=10`).pipe(
      map(response => 
        response.localidades.map((localidad: any) => ({
          nombre: localidad.nombre,
          provincia: localidad.provincia.nombre 
        }))
      )
    );
  }
}
```