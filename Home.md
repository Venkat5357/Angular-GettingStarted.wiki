
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { UserInfo } from './user.model';
import { Observable } from 'rxjs/Observable';
import { DataproviderService } from '../dataprovider.service';

@Injectable()
export class UserService {
  public user: UserInfo;
  constructor(private http: HttpClient, datastorage: DataproviderService) {
    this.getUserDetails().subscribe((response: UserInfo) => {
      this.user = response;
      datastorage.appStore.set('userData', <UserInfo>this.user);
    });
  }

  getUserDetailsOld(): UserInfo {
    let user = new UserInfo();
    this.http.get<UserInfo>('http://localhost:3000/userInfo').subscribe((response: UserInfo) => {
      console.log(response);
      user = response;
    });
    return user;
  }

  getUserDetails(): Observable<UserInfo> {
    if (this.user) {
      return Observable.of(this.user);
    } else {
      return this.http.get<UserInfo>('http://localhost:3000/userInfo').map((response: UserInfo) => {
        console.log(response);
        return response;
      });
    }
  }
}

export class UserInfo {

    constructor() {}
    private _firstName: string;
    private _lastName: string;
    public id: number;
    private _role: string;
    private _empType: string;

    get firstName(): string {
        return this._firstName;
    }

    set firstName(firstName: string) {
        this._firstName = firstName;
    }


    get lastName(): string {
        return this._firstName;
    }

    set lastName(lastName: string) {
        this._lastName = lastName;
    }


    get role(): string {
        return this._role;
    }

    set role(role: string) {
        this._role = role;
    }


    get empType(): string {
        return this._empType;
    }

    set empType(empType: string) {
        this._empType = empType;
    }

}
